# HiddenKernel Manager Updater — v0.3.1-beta (experimental)

## Recommended update method

Use Payload Manager's own supported self-update mechanism from its official repository. The official client restricts self-updates from custom repositories, uploads and USB. See the [official repository guide](https://github.com/itsPLK/ps5-payload-manager/blob/v0.6.5/CUSTOM_REPOSITORIES.md#L148-L158) and [official releases](https://github.com/itsPLK/ps5-payload-manager/releases).

DNS management is independent of updating Payload Manager. No particular DNS service is required by the official update method; a working network connection and DNS resolution are required. HiddenKernel already lists nanoDNS separately. There is no need to have the updater launch nanoDNS automatically.

## Existing experimental release

The published v0.3.1-beta is an unvalidated prerelease, not a recommended replacement for the official update method. Its original binary, tag and checksum remain unchanged. It has not been tested on a physical PS5. Do not autoload it.

The main development source (v0.3.2-dev) no longer launches nanoDNS or uses the local manager API to start DNS. Ordinary DNS resolution and HTTPS checks remain required. This source change is not a new published binary release, is not distributed in the HiddenKernel catalog, and has not been validated on a console. The existing immutable v0.3.1-beta release is unchanged.

The existing catalog entry is not automatically replaced by this prerelease. No attempt is made to bypass the client's reserved-name or self-update restrictions.
