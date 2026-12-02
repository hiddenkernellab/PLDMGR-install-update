# HiddenKernel Manager Updater — v0.3.1-beta

Native PS5 ELF: **HK-Manager-Updater.elf**. The filename and catalog ID
`hkl-manager-updater` deliberately avoid Payload Manager's reserved names
(`pldmgr*` and `*payload-manager*`), which can hide an entry from its dashboard.

## Behavior
1. Requests `POST http://127.0.0.1:8084/api/v1/launch?id=nanodns` through the running Payload Manager API.
2. If the API does not launch installed nanoDNS successfully, stops without modifying Manager.
3. Fetches the latest stable official itsPLK Payload Manager release, validates its GitHub asset digest and ELF SHA-256, preserves autoload configuration and backs up the old ELF before replacing it.

**Limitations:** Requires Payload Manager already running with its local API enabled,
and nanoDNS installed in that Manager. Launching twice can start two nanoDNS
instances. This is a beta not tested on physical PS5. Do not autoload this updater.

## Publication
The workflow compiles using the official v0.6.5 SDK and automatically creates
a prerelease `v0.3.1-beta` with the ELF and SHA-256 when the build succeeds.
HiddenKernel's `actualizador.py` imports the asset only after downloading
and verifying its SHA-256; it replaces the old catalog entry at that time.
