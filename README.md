# dbx for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for dbx 0.6.83,
packaged unmodified from the official upstream Docker image.
Official site: https://dbxio.com/
Help / documentation: https://github.com/t8y2/dbx
Source repository: https://github.com/fe2131-art/tos-dbx
Publisher: fe2131-art

## Package contents

The submitted package (`dbx-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `dbx-fe2131art.lang`, `dbx-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-dbx#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-dbx (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: (1) Telemetry: no analytics SDK or usage reporting was found in the upstream source (checked 2026-12-18). (2) Update check: when you open the update check in the app, it queries GitHub, R2 and CNB for the latest release info and changelog; it does not send usage data, and no automatic check at startup was found. (3) AI SQL assistant: optional, needs your own API key (Claude, OpenAI, Google, or a local model via Ollama); prompts and generated SQL are sent to the configured provider only, and nothing is sent to any AI provider unless you configure one. (4) Plugin/driver store: installing a plugin or JDBC driver from the built-in store downloads that package from the upstream store; nothing is downloaded automatically. (5) Target databases, message queues and middleware servers are provided by the user; dbx connects only to the servers you configure. (6) MCP server is a separate package and is not included. (7) Data sent outside the NAS: none by default, except (2)-(4) when you use them. This package is not affiliated with or endorsed by the DBX project.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: (1) Telemetry: no analytics SDK or usage reporting was found in the upstream source (checked 2026-12-18). (2) Update check: when you open the update check in the app, it queries GitHub, R2 and CNB for the latest release info and changelog; it does not send usage data, and no automatic check at startup was found. (3) AI SQL assistant: optional, needs your own API key (Claude, OpenAI, Google, or a local model via Ollama); prompts and generated SQL are sent to the configured provider only, and nothing is sent to any AI provider unless you configure one. (4) Plugin/driver store: installing a plugin or JDBC driver from the built-in store downloads that package from the upstream store; nothing is downloaded automatically. (5) Target databases, message queues and middleware servers are provided by the user; dbx connects only to the servers you configure. (6) MCP server is a separate package and is not included. (7) Data sent outside the NAS: none by default, except (2)-(4) when you use them. This package is not affiliated with or endorsed by the DBX project.
