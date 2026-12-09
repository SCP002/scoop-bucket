# scoop-bucket

[![Tests](https://github.com/SCP002/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/SCP002/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/SCP002/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/SCP002/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for apps that are not available in other package managers.
Manifests are kept up to date by the Excavator workflow.

| App | Manifest | Source |
| --- | --- | --- |
| Booru Studio | `booru-studio` | [SaltedShroom/Booru-Studio](https://github.com/SaltedShroom/Booru-Studio) |
| FlashTester | `flashtester` | [Dissimilis/FlashTester](https://github.com/Dissimilis/FlashTester) |
| Spytify | `spytify` | [spytify/spytify](https://github.com/spytify/spytify) |
| TagGUI | `taggui` | [jhc13/taggui](https://github.com/jhc13/taggui) |
| Zapret 2 GUI (development builds) | `zapret2` | [zapretdiscordyoutube/zapretgui](https://git.zapret.moe/zapretdiscordyoutube/zapretgui) |

Booru Studio and Zapret 2 come with installers: Scoop runs them silently, and uninstalls them only on
`scoop uninstall`, since updates install over the previous version. Zapret 2 installs a driver and needs
administrator rights.

## Install location

Apps with installers go to `%LOCALAPPDATA%\Programs` by default. Set an environment variable before
installing to put one elsewhere. A user variable is also read from the registry, so it works in sessions
started before it was set (UniGetUI, an open terminal). The folder must not be a junction or a symlink:
Zapret 2 refuses to install there.

Zapret 2 setup puts the app into a channel folder: `Dev` inside a folder named `Zapret`, or `Zapret\Dev`
inside any other. So `ZAPRET2_DIR=D:\Programs\Zapret` installs to `D:\Programs\Zapret\Dev`.

| Manifest | Default folder | Variable |
| --- | --- | --- |
| `booru-studio` | `%LOCALAPPDATA%\Programs\Booru-Studio` | `BOORU_STUDIO_DIR` |
| `zapret2` | `%LOCALAPPDATA%\Programs\Zapret\Dev` | `ZAPRET2_DIR` |

Portable apps (FlashTester, Spytify, TagGUI) stay in the Scoop apps folder.

## Usage

```pwsh
scoop bucket add scp002 https://github.com/SCP002/scoop-bucket
scoop install scp002/<manifest>
```
