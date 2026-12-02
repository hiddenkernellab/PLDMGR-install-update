# HiddenKernel Manager Updater — DNS separation (development)

Unpublished source-only change based on v0.3.1-beta. DNS management is independent: the program no longer starts nanoDNS, calls the local manager API or requires a specific DNS service. It still requires working DNS and verified HTTPS; resolution failures stop the operation. Existing verification and backup code is unchanged.

For normal Payload Manager self-updates use the official repository and the client's supported update mechanism. This branch is not a new catalog distribution or a way around reserved-name restrictions. No PS5 testing has been performed. Do not autoload.

The published v0.3.1-beta remains unchanged. This branch is not a release.
