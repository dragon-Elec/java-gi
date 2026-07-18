# Imbric Patches

This fork of [java-gi](https://codeberg.org/java-gi/java-gi) maintains two patches required for Imbric's GIO binding generation. These patches are not upstream because they address GNOME metadata bugs and Imbric-specific workflow requirements.

## Patches

### 1. GPid Pointer Fix (`TypedValueGenerator.java:383`)

**Problem:** On older GNOME versions (pre-46), `GPid` GIR metadata incorrectly defines it as a pointer type instead of `gint`. The generator produces `Pid.getAddressValues(...)` which uses pointer-sized (8-byte) operations, but the runtime value is a 4-byte int.

**Fix:** Replace `elemType.typeName()` with `ClassNames.ALIAS` in the array allocation code path. This forces `Alias.getAddressValues(...)` — the generic base class that handles pointer-sized values correctly regardless of GIR metadata.

**When removable:** When Imbric drops support for GNOME < 46, or when upstream fixes the GPid metadata handling.

**Upstream status:** Not fixed. Upstream refactored type handling (`getTypeName()` helper) but doesn't address the GPid pointer-vs-int metadata bug.

### 2. Override Priority (`Library.java:put()`)

**Problem:** The java-gi generator bundles GIR files internally. When Imbric passes CLI `.gir` files (e.g., `-d /usr/share/gir-1.0/Gio-2.0.gir`), both bundled and CLI versions load, causing duplicate namespace errors.

**Fix:** In `Library.put()`, remove any existing repository that has the same namespace before adding the new one. This allows CLI-provided GIR files to override bundled ones.

**When removable:** When upstream adds native CLI GIR override support, or when Imbric stops using CLI GIR files.

**Upstream status:** Not supported. The generator assumes bundled GIR files are authoritative.

## Maintaining This Fork

- **Branch:** `imbric-patches` (based on upstream `main`)
- **Upstream:** `codeberg/main` — https://codeberg.org/java-gi/java-gi
- **GitHub mirror:** `origin/imbric-patches` — https://github.com/dragon-Elec/java-gi
- **Sync with upstream:** `git fetch codeberg && git merge codeberg/main`
- **Rebuild bindings:** `cd /path/to/imbric-kt && ./scripts/generate_bindings.sh`

## Patch Delta

Total: 2 files, 9 lines changed (8 added, 1 modified).

```
generator/src/main/java/org/javagi/gir/Library.java                    | +8
generator/src/main/java/org/javagi/generators/TypedValueGenerator.java | ±1
```
