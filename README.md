# Lightshifter 3DS Homebrew

![Lightshifter 3DS Homebrew](banner.png)

[![QR code for the index page](qr/index-qr.png)](https://github.com/Lightshifter/3ds-homebrew-apps)

Homebrew apps by **Lightshifter** for the New Nintendo 3DS. Each app has its own repository with the source code, setup notes, a v1.0 release and an FBI QR code.

**Install on your 3DS:** download the CIA from an app's release page, or in FBI choose *Remote Install*, then *Scan QR Code*, and scan that app's QR code below.

## Apps

| App | What it does | Repository | FBI QR code |
| --- | --- | --- | --- |
| 3DS Battery | See your battery, down to the percent | [Lightshifter/3ds-battery](https://github.com/Lightshifter/3ds-battery) | [![3DS Battery QR](qr/3ds-battery.png)](https://github.com/Lightshifter/3ds-battery/releases/download/v1.0/Lightshifter-3DS-Battery-v1.0.cia) |
| HA Remote 3DS | Control your smart home from 3DS | [Lightshifter/3ds-home-assistant](https://github.com/Lightshifter/3ds-home-assistant) | [![HA Remote 3DS QR](qr/3ds-home-assistant.png)](https://github.com/Lightshifter/3ds-home-assistant/releases/download/v1.0/Lightshifter-HA-Remote-3DS-v1.0.cia) |
| Zelda Save Vault | Back up your Zelda saves safely | [Lightshifter/3ds-zelda-save-vault](https://github.com/Lightshifter/3ds-zelda-save-vault) | [![Zelda Save Vault QR](qr/3ds-zelda-save-vault.png)](https://github.com/Lightshifter/3ds-zelda-save-vault/releases/download/v1.0/Lightshifter-Zelda-Save-Vault-v1.0.cia) |
| 3D Desk Clock | Stereoscopic 3D desk clock | [Lightshifter/3ds-3d-clock](https://github.com/Lightshifter/3ds-3d-clock) | [![3D Desk Clock QR](qr/3ds-3d-clock.png)](https://github.com/Lightshifter/3ds-3d-clock/releases/download/v1.0/Lightshifter-3D-Desk-Clock-v1.0.cia) |
| Plex Remote 3DS | Control Plex playback from your 3DS | [Lightshifter/3ds-plex](https://github.com/Lightshifter/3ds-plex) | [![Plex Remote 3DS QR](qr/3ds-plex.png)](https://github.com/Lightshifter/3ds-plex/releases/download/v1.0/Lightshifter-Plex-Remote-3DS-v1.0.cia) |
| 3DS HW Tester | Check your New 3DS hardware | [Lightshifter/3ds-hw-tester](https://github.com/Lightshifter/3ds-hw-tester) | [![3DS HW Tester QR](qr/3ds-hw-tester.png)](https://github.com/Lightshifter/3ds-hw-tester/releases/download/v1.0/Lightshifter-3DS-HW-Tester-v1.0.cia) |
| Remote Mouse 3DS | Turn your 3DS into a trackpad | [Lightshifter/3ds-remote-mouse](https://github.com/Lightshifter/3ds-remote-mouse) | [![Remote Mouse 3DS QR](qr/3ds-remote-mouse.png)](https://github.com/Lightshifter/3ds-remote-mouse/releases/download/v1.0/Lightshifter-Remote-Mouse-3DS-v1.0.cia) |
| Shutdown | Turn off your 3DS without the power button | [Lightshifter/3ds-shutdown](https://github.com/Lightshifter/3ds-shutdown) | [![Shutdown QR](qr/3ds-shutdown.png)](https://github.com/Lightshifter/3ds-shutdown/releases/download/v1.0/Shutdown.cia) |

## Wind Waker 3D

The Lightshifter fork of the Wind Waker 3D port, with full stereoscopic 3D.

- Repository: [Lightshifter/wind-waker-3d](https://github.com/Lightshifter/wind-waker-3d)
- Release: [Wind Waker 3D v1.0](https://github.com/Lightshifter/wind-waker-3d/releases/tag/v1.0)
- FBI QR code:

[![Wind Waker 3D QR](https://raw.githubusercontent.com/Lightshifter/wind-waker-3d/bottom-ui-redesign/lightshifter/qr-fbi-cia.png)](https://github.com/Lightshifter/wind-waker-3d/releases/download/v1.0/WindWaker3D-Lightshifter-v1.0-USA.cia)

## FireRed 3DS: Lightshifter 3D Fork

Stereoscopic 3D, ADHD mode and hinge LED battle alerts for New Nintendo 3DS and New Nintendo 3DS XL. Based on FireRed 3DS v0.6.0. **Requires your own Pokémon FireRed (USA, Rev 1) ROM.**

- Repository: [Lightshifter/Pokemon-FireRed-3DS](https://github.com/Lightshifter/Pokemon-FireRed-3DS)
- Release: [FireRed 3DS: Lightshifter 3D Fork v1.0](https://github.com/Lightshifter/Pokemon-FireRed-3DS/releases/tag/v1.0)
- Install the game data and the release's 3DSX first, following the repository README. Back up your save.
- FBI QR code for the HOME Menu forwarder CIA only:

[![FireRed 3DS forwarder QR](qr/firered-3d.png)](https://github.com/Lightshifter/Pokemon-FireRed-3DS/releases/download/v1.0/FireRed3DS-Forwarder.cia)

## Setup notes

- HA Remote 3DS reads your own Home Assistant address and token from `sdmc:/3ds/ha-remote/config.txt`.
- Plex Remote 3DS reads your own Plex server IP and token from `sdmc:/3ds/plex-remote/config.txt`.
- Remote Mouse 3DS finds your PC automatically. A manual PC IP is saved in `sdmc:/3ds/remote-mouse/config.txt`.

## License

MIT License, copyright Lightshifter. See [LICENSE](LICENSE).

## Disclaimer

Unofficial homebrew, use at your own risk. Not affiliated with Nintendo.
