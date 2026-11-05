# The Configuration Hierarchy

This document explains how Ficus organizes config files into a hierarchy, and exactly how
that hierarchy is resolved into a single merged config when you request one.

Throughout this document we use the two standard scopes that ship with Ficus

- `hostname` — overrides for a specific computer (e.g. `w10dtburno`)
- `subject_id` — overrides for a specific subject (e.g. `614173`)

## 1. Vocabulary

| Term                       | Meaning                                                                                                                                                                            | Example                            |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| **namespace**              | Groups config files for one piece of software/project across all scopes.                                                                                                           | `vr_frg`, `open_ephys`             |
| **scope**                  | An override *level* in the hierarchy. Each scope is a top-level folder.                                                                                                            | `hostname`, `subject_id`           |
| **scope identifier**       | A concrete value *within* a scope, represented as a subfolder.                                                                                                                     | `hostname=w10dtburno`              |
| **mode**                   | An optional extra override dimension *within* a scope folder, represented as a file. Every folder has a `default` mode (`default.yml`); other files (`galen.yml`) are other modes. | `default`, `galen`                 |
| **scope resolution order** | The order in which scopes are merged. Determined by the order of the `scope_identifiers` dict you pass in.                                                                         | `defaults → hostname → subject_id` |
| **override stack**         | The ordered list of concrete files that are merged to produce the final config.                                                                                                    | see below                          |

The `defaults` scope is special: it always exists, is always merged **first** (lowest
precedence), and has an implied scope identifier, so its folder level is omitted.

---

## 2. Directory layout

Every config file lives at a path with this shape:

```
defaults/{namespace}/{mode}.yml                        # the defaults scope (identifier omitted)
{scope}/{scope_identifier}/{namespace}/{mode}.yml      # scoped overrides
```

### Example project structure

```
data_store_root/
├── defaults/                          # scope: defaults (always merged first)
│   ├── vr_frg/                        #   namespace
│   │   ├── default.yml                #     base config for everyone
│   │   └── with_sniff_detector.yml    #     mode: extra overrides on top of default.yml
│   └── open_ephys/
│       ├── default.yml
│       └── galen.yml
│
├── hostname/                          # scope: hostname
│   ├── w10dtburno/                    #   scope identifier
│   │   └── vr_frg/                    #     namespace
│   │       ├── default.yml            #       machine-specific overrides
│   │       └── with_sniff_detector.yml
│   └── w10dtgawk/
│       └── open_ephys/
│           ├── default.yml
│           └── galen.yml
│
└── subject_id/                        # scope: subject_id
    └── 614173/                        #   scope identifier
        └── vr_frg/
            └── default.yml            #       subject-specific overrides
```

A few structural rules:

- A scope identifier folder only needs to contain the namespaces (and files) that
  actually have overrides. Missing folders are simply skipped during merging.
- Files may be `.yml`, `.yaml`, or `.json` — the stem (`default`, `galen`, ...) is what
  identifies the mode.
- `'mode'` is a reserved word and cannot be used as a scope name.

---

## 3. How the override stack is built

When you call:

```python
get_config(
    data_store=data_store,
    namespace="vr_frg",
    scope_identifiers={"hostname": "w10dtburno", "subject_id": "614173"},
    mode="default",
)
```

Ficus builds the **override stack** — the ordered list of files to merge — using two
nested ordering rules:

1. **Across scopes**: `defaults` first, then each scope in the *order of the
   `scope_identifiers` dict*. Later scopes have higher precedence.
2. **Within a scope folder**: `default.{ext}` first, then `{mode}.{ext}` (when a
   non-default mode is requested). The mode file overrides the default file *at the
   same scope*.

```
          LOWEST precedence                                 HIGHEST precedence
          (merged first)                                    (merged last, wins)

  defaults/vr_frg/           hostname/w10dtburno/vr_frg/    subject_id/614173/vr_frg/
 ┌────────────────┐         ┌────────────────┐             ┌────────────────┐
 │  default.yml   │ ──────▶ │  default.yml   │ ──────────▶ │  default.yml   │
 └────────────────┘ merge   └────────────────┘   merge     └────────────────┘
```

With a non-default mode (`mode="with_sniff_detector"`), each scope contributes up to
two files — default first, then the mode file:

```
 defaults/vr_frg/              hostname/w10dtburno/vr_frg/     subject_id/614173/vr_frg/

 default.yml                                                              ▲ higher
   ▲ overridden by                                                        │ precedence
 with_sniff_detector.yml                                                  │
   ▲ overridden by
 ────────────────────────▶    default.yml
                                ▲ overridden by
                              with_sniff_detector.yml
                                ▲ overridden by
                              ──────────────────────────▶     default.yml   (wins)
```

So the full precedence list, lowest → highest, for two scopes and a mode is:

```
1. defaults/{namespace}/default.yml
2. defaults/{namespace}/{mode}.yml                          (if present)
3. hostname/{hostname}/{namespace}/default.yml              (if present)
4. hostname/{hostname}/{namespace}/{mode}.yml               (if present)
5. subject_id/{subject_id}/{namespace}/default.yml          (if present)
6. subject_id/{subject_id}/{namespace}/{mode}.yml           (if present)   ← wins
```

```mermaid
flowchart TD
    A["defaults/{ns}/default.yml"] --> B["defaults/{ns}/{mode}.yml"]
    B --> C["hostname/{host}/{ns}/default.yml"]
    C --> D["hostname/{host}/{ns}/{mode}.yml"]
    D --> E["subject_id/{sid}/{ns}/default.yml"]
    E --> F["subject_id/{sid}/{ns}/{mode}.yml"]
    F --> G(("merged config"))

    style A fill:#e8f5e9,color:#000
    style G fill:#fff3e0,color:#000
```

> [!IMPORTANT]
> The `scope_identifiers` **dict order drives merge order**. 
> `{"hostname": ..., "subject_id": ...}` means subject values beat hostname values.
> Swap the order and hostname values would win instead. The `defaults` scope is always
> prepended automatically.

> [!NOTE]
> When requesting a non-default mode, the mode file must exist in at least one scope,
> and in the highest-precedence scope folder that contains files for the namespace —
> otherwise `get_config` raises `ConfigNotFoundError`.

---

## 4. Merge semantics (`deep_update`)

Adjacent files in the stack are combined with a recursive dictionary merge:

- **Nested dicts are merged key-by-key**, recursively. Higher-precedence files only
  need to contain the keys they want to change — sibling keys survive untouched.
- **Scalars are replaced** by the higher-precedence value.
- **Lists are replaced wholesale**, never concatenated or element-merged.
- **Missing keys are appended** — a key that exists only in a higher-precedence file
  simply gets added to the result.
- **Type mismatches replace** — if a lower scope has a dict and a higher scope has a
  scalar for the same key (or vice versa), the higher value wins entirely.

---

## 5. Worked example: field-by-field override

Project structure:

```
defaults/vr_frg/default.yml
hostname/w10dtburno/vr_frg/default.yml
subject_id/614173/vr_frg/default.yml
```

### The three files

**`defaults/vr_frg/default.yml`** — the complete base config:

```yaml
version: 1.0
camera:
  fps: 60
  exposure_ms: 5
manipulator:
  com_port: COM1
  subject_offset:
    x_mm: 0.0
    y_mm: 0.0
reward_sizes: [2, 4, 8]
```

**`hostname/w10dtburno/vr_frg/default.yml`** — only what differs on this machine:

```yaml
camera:
  exposure_ms: 8        # this rig is darker
manipulator:
  com_port: COM7        # different USB wiring
```

**`subject_id/614173/vr_frg/default.yml`** — only what differs for this mouse:

```yaml
manipulator:
  subject_offset:
    x_mm: 1.25          # this mouse's skull shape
reward_sizes: [3, 6]    # lists replace, they do NOT merge
```

### The merge, step by step

```python
get_config(
    data_store=data_store,
    namespace="vr_frg",
    scope_identifiers={"hostname": "w10dtburno", "subject_id": "614173"},
)
```

**Step 1** — start from `defaults/vr_frg/default.yml` (the full base above).

**Step 2** — deep-merge the hostname file on top:

```yaml
version: 1.0
camera:
  fps: 60               # kept from defaults (sibling key untouched)
  exposure_ms: 8        # ← overridden by hostname
manipulator:
  com_port: COM7        # ← overridden by hostname
  subject_offset:
    x_mm: 0.0
    y_mm: 0.0
reward_sizes: [2, 4, 8]
```

**Step 3** — deep-merge the subject file on top:

```yaml
version: 1.0
camera:
  fps: 60
  exposure_ms: 8        # hostname override survives (subject didn't touch it)
manipulator:
  com_port: COM7        # hostname override survives
  subject_offset:
    x_mm: 1.25          # ← overridden by subject
    y_mm: 0.0           # kept from defaults (deep merge preserves siblings)
reward_sizes: [3, 6]    # ← replaced wholesale by subject (lists don't merge)
```

That final document is what `get_config(...)` returns in `ConfigObject.data`, together
with the override stack it used:

```python
config.override_stack
# [defaults/vr_frg/default.yml,
#  hostname/w10dtburno/vr_frg/default.yml,
#  subject_id/614173/vr_frg/default.yml]
```

### Field provenance at a glance

| Field                             | defaults    | hostname | subject_id | Final value | Winner     |
| --------------------------------- | ----------- | -------- | ---------- | ----------- | ---------- |
| `version`                         | `1.0`       | —        | —          | `1.0`       | defaults   |
| `camera.fps`                      | `60`        | —        | —          | `60`        | defaults   |
| `camera.exposure_ms`              | `5`         | `8`      | —          | `8`         | hostname   |
| `manipulator.com_port`            | `COM1`      | `COM7`   | —          | `COM7`      | hostname   |
| `manipulator.subject_offset.x_mm` | `0.0`       | —        | `1.25`     | `1.25`      | subject_id |
| `manipulator.subject_offset.y_mm` | `0.0`       | —        | —          | `0.0`       | defaults   |
| `reward_sizes`                    | `[2, 4, 8]` | —        | `[3, 6]`   | `[3, 6]`    | subject_id |

---

## 6. Modes within the hierarchy

Modes add a second override dimension *inside* each scope folder, without adding a new
scope. Requesting `mode="with_sniff_detector"`:

```python
get_config(
    data_store=data_store,
    namespace="vr_frg",
    scope_identifiers={"hostname": "w10dtburno"},
    mode="with_sniff_detector",
)
```

builds this stack (files that don't exist are skipped):

```
defaults/vr_frg/default.yml                              ← base
defaults/vr_frg/with_sniff_detector.yml                  ← mode overrides, defaults scope
hostname/w10dtburno/vr_frg/default.yml                   ← machine overrides
hostname/w10dtburno/vr_frg/with_sniff_detector.yml       ← mode overrides, machine scope (wins)
```

Think of it as a grid — the stack walks left-to-right, and within each column
bottom-to-top:

```
                 defaults         hostname          subject_id
               ┌─────────────┬──────────────────┬──────────────┐
  {mode}.yml   │     2       │        4         │      6       │  ← higher within scope
               ├─────────────┼──────────────────┼──────────────┤
  default.yml  │     1       │        3         │      5       │
               └─────────────┴──────────────────┴──────────────┘
                 low precedence  ──────────────▶  high precedence
```

Only one mode can be active per request; a mode file is just a sparse override of the
`default` mode at the same scope.

---

## 7. How the hierarchy affects saving

`save_config` runs the hierarchy in reverse ("deep save"). Given a payload and the same
`scope_identifiers`, each field is written back to the file where it currently lives,
walking from highest precedence down:

```mermaid
flowchart TD
    P["payload to save"] --> S1{"field exists in<br/>subject_id file?"}
    S1 -- yes --> W1["write it there"]
    S1 -- no --> S2{"field exists in<br/>hostname file?"}
    S2 -- yes --> W2["write it there"]
    S2 -- no --> S3{"field exists in<br/>defaults file?"}
    S3 -- yes --> W3["write it there*"]
    S3 -- no --> S4{"append_new_fields_to_last_scope?"}
    S4 -- yes --> W4["write to highest-precedence scope"]
    S4 -- no --> E["ConfigMutatedError"]
```

\* unless `overwrite_defaults=False` (the default), in which case changes that would
land in a `default.*` file are redirected to `{mode}.{suffix}` at the same scope, so
shared defaults are never silently mutated.

This means the sparse structure of the hierarchy is self-maintaining: a hostname-level
field edited through a merged config is saved back to the hostname file, a
subject-level field back to the subject file, and defaults stay protected.

---

## 8. Takeaways

- **One path shape**: `{scope}/{scope_identifier}/{namespace}/{mode}.yml`, with
  `defaults/{namespace}/{mode}.yml` as the ever-present base.
- **Two ordering rules**: scopes merge in `scope_identifiers` dict order (defaults
  always first); within a scope, `default.yml` then `{mode}.yml`.
- **Deep merge**: dicts merge recursively, scalars and lists replace, new keys append.
- **Keep override files sparse**: store only the fields that actually differ at each
  scope — the hierarchy fills in everything else.