# wikijs for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for wikijs 2.5.317-1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/requarks/wiki-v2
Help / documentation: https://docs.requarks.io/
Source repository: https://github.com/fe2131-art/tos-wikijs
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

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-wikijs#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-wikijs (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Wiki.js contacts graph.requarks.io daily to sync locales and check for updates (sends only version, channel and locale code). Telemetry is ON by default in the setup wizard and can be turned off; when on, it sends anonymized install/startup data (version, OS, CPU/RAM, DB type) with a random client ID to graph.requarks.io. No wiki content, user data or credentials are sent, except PlantUML diagram text, sent to plantuml.requarks.io only in pages with a PlantUML block.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Wiki.js contacts graph.requarks.io daily to sync locales and check for updates (sends only version, channel and locale code). Telemetry is ON by default in the setup wizard and can be turned off; when on, it sends anonymized install/startup data (version, OS, CPU/RAM, DB type) with a random client ID to graph.requarks.io. No wiki content, user data or credentials are sent, except PlantUML diagram text, sent to plantuml.requarks.io only in pages with a PlantUML block.
