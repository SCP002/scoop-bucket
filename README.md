# scoop-bucket

[![Tests](https://github.com/SCP002/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/SCP002/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/SCP002/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/SCP002/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for apps that are not available in other package managers.
Manifests are kept up to date by the Excavator workflow.

| App | Manifest | Source |
| --- | --- | --- |
| Booru Studio | `booru-studio` | [SaltedShroom/Booru-Studio](https://github.com/SaltedShroom/Booru-Studio) |
| TagGUI | `taggui` | [jhc13/taggui](https://github.com/jhc13/taggui) |
| Zapret 2 GUI (development builds) | `zapret2` | [zapretdiscordyoutube/zapretgui](https://git.zapret.moe/zapretdiscordyoutube/zapretgui) |

Booru Studio and Zapret 2 come with installers: Scoop runs them silently, and uninstalls them only on
`scoop uninstall`, since updates install over the previous version. Zapret 2 installs a driver and needs
administrator rights.

## Usage

```pwsh
scoop bucket add scp002 https://github.com/SCP002/scoop-bucket
scoop install scp002/<manifest>
```
