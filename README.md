# HiddenKernel Manager Updater — v0.3.2-beta (experimental)

## Recommended update method

Use Payload Manager's own supported self-update mechanism from its official repository. The official client restricts self-updates from custom repositories, uploads and USB. See the [official repository guide](https://github.com/itsPLK/ps5-payload-manager/blob/v0.6.5/CUSTOM_REPOSITORIES.md#L148-L158) and [official releases](https://github.com/itsPLK/ps5-payload-manager/releases).

DNS management is independent of updating Payload Manager. No particular DNS service is required by the official update method; a working network connection and DNS resolution are required. HiddenKernel already lists nanoDNS separately. There is no need to have the updater launch nanoDNS automatically.

## Experimental utility

Version v0.3.2-beta is an auxiliary payload distributed under the honest ID `hkl-manager-updater`; it is not presented as Payload Manager's own self-update entry. It has not been tested on a physical PS5 and must not be autoloaded.

It no longer launches nanoDNS or uses the local Manager API to start DNS. Ordinary DNS resolution and HTTPS checks remain required. The nanoDNS catalog entry remains separate.

The utility discovers the latest stable official Manager release at runtime, validates the release asset digest supplied by GitHub and preserves the existing autoload setting. Payload Manager only accepts its own self-update metadata from the official repository, so the official method above remains the supported route.
