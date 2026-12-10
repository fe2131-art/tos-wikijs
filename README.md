# wikijs for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for wikijs 2.5.317,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/requarks/wiki-v2
Help / documentation: https://docs.requarks.io/
Publisher: fe2131-art

## Package contents

The submitted package (`wikijs-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `wikijs-fe2131art.lang`, `wikijs-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Wiki.js may contact graph.requarks.io to sync locales and check for updates; no wiki content, user data or credentials are sent. Telemetry is offered in the setup wizard and can be left off. Root-start exemption: the official image runs as the node user with no step that chowns the TOS data folder, so a root-owned data folder would make the SQLite database and uploads unwritable and first boot would fail; root affects only file ownership inside the mounted data folder.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Wiki.js may contact graph.requarks.io to sync locales and check for updates; no wiki content, user data or credentials are sent. Telemetry is offered in the setup wizard and can be left off.
