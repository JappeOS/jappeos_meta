<h1 align="center">
  <img src="https://raw.githubusercontent.com/JappeOS/JappeOS/dev/Icons/jappeos-logo-banner-white-512.png" width="120"><br>
  jappeos_meta
</h1>

<p align="center">
  <strong>System metapackages for JappeOS.</strong>
</p>

<p align="center">
  <a href="./issues"><img src="https://img.shields.io/github/issues/JappeOS/jappeos_meta?style=plastic&color=edda09"></a>
  <a href="./pulls"><img src="https://img.shields.io/github/issues-pr/JappeOS/jappeos_meta?style=plastic&color=40a842"></a>
  <a href="./blob/main/LICENSE"><img src="https://img.shields.io/github/license/JappeOS/jappeos_meta?style=plastic&color=9d09ed"></a>
  <img src="https://img.shields.io/badge/arch-x86__64-blue?style=plastic">
  <img src="https://img.shields.io/badge/status-experimental-orange?style=plastic">
  <a href="https://discord.gg/dRtU4HR"><img src="https://img.shields.io/discord/716673375946407972?style=plastic&color=3250a8"></a>
</p>

---

## Overview

System metapackages for JappeOS. Metapackages are packages that simply provide/depend on other packages.
This repository contains three meta packages:
* `jappeos_meta_base`: Base system packages installed on every JappeOS system.
* `jappeos_meta_base_live`: Live system packages installed on every JappeOS ISO image file, for installation and recovery environments.
* `jappeos_meta_base_gui`: Packages that provide a GUI environment for JappeOS, consisting of the graphical desktop environment and other graphical apps and libraries.

Check the [`PKGBUILD`](./PKGBUILD) file for a full list of packages.

## Features

* Provides all JappeOS system packages in `jappeos_meta_base`, `jappeos_meta_base_live` and `jappeos_meta_base_gui` -- explained above.

## Role in the OS

Provides basically the entire JappeOS system, which consists of packages.

## Contributing

Contributions of all kinds are welcome and appreciated. You can help the project by:

- ⭐ Starring the repository to show your support
- 💖 Sponsoring the project (if available)
- 🐞 Reporting bugs via [GitHub Issues](./issues)
- 💡 Requesting or discussing new features

For code contributions, please see [`CONTRIBUTING.md`](./CONTRIBUTING.md) for guidelines.

## License

This repository is part of the JappeOS project and is licensed under the terms described in the [`LICENSE`](./LICENSE) file.