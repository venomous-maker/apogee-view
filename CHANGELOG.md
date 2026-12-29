# Changelog

Every release of apogee-view, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.4.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.4.0 (2026-12-29)

- Needs grav 1.24.0 or later, and the new releases of the packages it depends on.

### Added

- `bench/view.grav`: benchmarks.

### Changed

- Rendering does about 8% less work (no measurable change in time), and parsing a template
  no longer copies the rest of the file for every `{{`.

### Fixed

- An escaped quote inside a directive's arguments ended the string:
  `@if(title == "a\")")` was an error. (In Grav's editor support, `grav-template.js`
  follows this parser and needs the same change.)

## 0.3.0 (2026-12-18)

### Security

- `@json(...)` and the `json` filter write `<`, `>` and `&` (and U+2028, U+2029) as
  `\u` escapes, so a value holding `</script>` cannot end the script it is written into.
  The value a script reads is the same. (Issue #1, reported by @Steiner-254.)

## 0.2.2 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-container 0.2.1, apogee-http 0.3.1.

## 0.2.1 (2026-11-25)

### Dependencies

- Uses apogee-http 0.3.0 (from their GitHub tags).

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

Templates for [Apogee](https://github.com/venomous-maker), with Blade's syntax where it makes sense, plus filters and a few more directives. Templates are files (`resources/views/users/show.tpl.html` is `"users.show"`), parsed once into a tree and re-read only when the file changes (`checkForChanges`).
