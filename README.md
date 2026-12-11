# Metabase for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Metabase](https://github.com/metabase/metabase) — an open-source
business intelligence tool: connect your databases and build charts
and dashboards from the web UI — for TerraMaster NAS devices running
TOS 7.0+.

Single container. Packaged from the official Metabase Docker image on
Docker Hub, `metabase/metabase:v0.65.8` (Java server with its
embedded H2 database).

## License

Metabase is **AGPL-3.0 licensed for the open source edition** (see
`upstream-LICENSE.txt`, the project's own LICENSE file at the v0.65.8
tag, and `upstream-LICENSE-AGPL.txt`, the full AGPL-3.0 text). The
LICENSE file states that code outside the top-level `enterprise/`
directory is AGPL, code inside `enterprise/` is under the Metabase
Commercial License, and that binaries at
`hub.docker.com/metabase/metabase` are released under the AGPL (the
enterprise binaries live at `hub.docker.com/metabase/metabase-enterprise`).
The packaged OSS image was verified to contain no Metabase
enterprise-edition implementation code (only OSS-side dispatch stubs
and unrelated third-party classes), so **enterprise features are not
included in this open source edition and need a Metabase commercial
license**. The open source edition itself runs without a license key.

## First run

Metabase has **no default password and no pre-created account**. On
first run, create your administrator account in the setup wizard —
the setup page appears while no user exists. Until the setup is
completed anyone who can reach the port can open the wizard, so keep
the app on the local network and complete the setup promptly. All data
(the embedded H2 application database) is stored in the TOS data
folder — back it up with the rest of the NAS data.

Only the Web UI port is published. First boot runs H2 migrations and
can take a few minutes. Metabase is a heavy JVM service — do not
expect low resource use.

## Package contents

The submitted package (`metabase-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide, Chapter 9 (Docker Development) and contains
exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `metabase-fe2131art.lang` | Multilingual listing text (26 languages) |
| `metabase-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`metabase/metabase:v0.65.8` (multi-architecture:
`linux/amd64` + `linux/arm64`), pinned to a fixed version tag.
Only the Web UI port is published (18120 → 3000). The image ships
no HEALTHCHECK of its own, so the compose defines a probe of the
backend's `/api/health` endpoint (200 `{"status":"ok"}` once up,
503 while starting).

## Rebuilding

`build_packages.py` rebuilds the submitted package deterministically
from `src/metabase/` — rebuilding the same sources reproduces the
same sha256 for both archives:

```sh
python3 build_packages.py
```

Submitted digests:

- x86_64: `8e2df357aee3db840308be94c7f51ce79d82562362f16af46f6e4789355970b5`
- aarch64: `0f757735d073e38fa1b33aca46e910a90f4f719319e503bf15da59b27cf68790`

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-metabase#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
