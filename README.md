# electron-builder appId to uninstall GUID calculator

Compute the Windows uninstall GUID, registry keys and installer mutex that electron-builder's NSIS target derives from an appId, entirely in your browser.

**Live demo:** https://0xelitesystem.github.io/electron-appid-uninstall-guid-calculator/

## Use

Type the identity fields from your `package.json` build block and read the result:

| You supply | You get |
| --- | --- |
| `appId` | `APP_GUID`, `UNINSTALL_APP_KEY`, the full uninstall registry path, `INSTALL_REGISTRY_KEY`, and the single-installer mutex name |
| `name`, `productName`, `executableName` | `sanitizedName`, `PRODUCT_FILENAME`, and the updater cache directory |
| `nsis.oneClick`, `nsis.perMachine` | `APP_FILENAME` and the resulting default `INSTDIR` |

Every output row is labelled with the input it came from, because the two halves do not overlap.

Press **Run self test** to execute the built-in checks: published SHA-1 vectors, known UUID v5 pairs,
filename sanitisation cases, both branches of the install directory rule, and one positive control that
must always fail. A checker that has never produced a failure has not been tested.

## Why this exists

The uninstall and upgrade lookup is keyed on a GUID, and that GUID is derived from the `appId` string
alone by UUID version 5 against a namespace fixed inside electron-builder. Two builds that agree on
product name, publisher, version and file layout but differ in `appId` write different uninstall
registry keys. The new installer does not find the old install, so it does not upgrade it, and the user
ends up with two entries in Add or Remove Programs.

The install directory is the trap. It is derived from completely different fields, so it can stay
byte identical while the identity underneath it changes. Renaming an `appId` prefix looks harmless
right up until the first shipped update.

That answer is a pure function of strings, so there is no reason to build an installer, install it, and
open the registry to find it out. This page computes it before you commit to the name.

Two things this page deliberately refuses to overstate:

- Setting `nsis.guid` explicitly **bypasses the derivation entirely**. The NSIS target reads that option
  first and only falls through to the UUID version 5 derivation when it is absent.
- The install directory rule is **conditional, never flat**. `APP_FILENAME` uses the product filename
  only when the condition `(not oneClick) or perMachine` holds and the product filename matches the
  permitted character set. Otherwise it falls back to the sanitised package name. The page shows which
  branch your configuration actually takes.

This is installer identity. It has nothing to do with code signing, publisher identity, notarization
or certificates, which are a separate subsystem.

## Accuracy

The derivation was reimplemented from the behaviour of app-builder-lib 26.15.3, read on 2026-09-05, and
the page carries that version stamp visibly. The implementation is checked against published FIPS 180-4
SHA-1 test vectors and against UUID version 5 values produced by the reference implementation, including
non-ASCII and astral plane input. Filename sanitisation and the install directory branch are checked
against the behaviour of the packages electron-builder itself uses.

Measured across the 37 top level desktop application build configurations this author maintains, on
2026-09-05: every one leaves `nsis.guid` unset, so the derivation runs for all of them, and every one
sets `perMachine` to false. Thirty six set `oneClick` to false and one sets it to true, which is exactly
the split that decides whether the install directory uses the product filename or the sanitised name.
Individual application identifiers are not published here.

SHA-1 is used because that is what UUID version 5 specifies. It is a name derivation, not a security
control, and nothing here depends on SHA-1 being collision resistant.

## Privacy

Everything runs in your browser. There is no network request of any kind: no remote script, no remote
stylesheet, no font fetch, no analytics, no telemetry, no error reporting. Nothing you type is uploaded,
logged, stored or transmitted anywhere. The page works with the network cable unplugged, and because it
uses no browser cryptography API that requires a secure context, it also works when opened directly
from a local file.

## Run locally

```
git clone https://github.com/0xelitesystem/electron-appid-uninstall-guid-calculator.git
cd electron-appid-uninstall-guid-calculator
```

Open `index.html` in a browser. That is the whole thing. If you prefer to serve it:

```
python -m http.server 8000
```

## Build

There is no build. One self-contained `index.html` with inline CSS and JavaScript, no dependencies,
no package manager, no bundler, no build step.

## Accessibility

The colour palette is verified by arithmetic rather than by eye: every text token is measured against
every background token in both the light and dark schemes, and the worst pair clears the WCAG AA
contrast minimum of 4.5 to 1. Control boundaries clear the 3 to 1 minimum for non-text contrast.
The interface is fully operable by keyboard with a visible focus indicator, every input has a
programmatic label, results are announced in a live region, and no result is conveyed by colour alone.
The page honours your system light or dark preference.

## Third-party notices

No third-party code is reproduced in this repository. There are no dependencies and nothing is vendored.

The behaviour was reimplemented by reading the published behaviour of electron-builder and its
supporting packages, and by verifying the output of this implementation against theirs. No source code
was copied, and no source code from those projects is present here. Named projects and trademarks belong
to their respective owners.

This project is independent and is not affiliated with, endorsed by, or sponsored by electron-builder,
its maintainers, Microsoft, or any other named party.

## Related

- https://github.com/0xelitesystem/electron-release-matrix-auditor
- https://github.com/0xelitesystem/staged-rollout-cohort-simulator
- https://github.com/0xelitesystem/uuid-and-ulid-generator

## License

MIT. Copyright (c) 2026 RBL Industries LLC.

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).
