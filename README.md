<div align="center">

<img src="snap/gui/visigrid.png" alt="VisiGrid logo" width="128" />

# VisiGrid

**A fast, keyboard-driven spreadsheet.**

[![visigrid](https://snapcraft.io/visigrid/badge.svg)](https://snapcraft.io/visigrid)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [VisiGrid](https://github.com/VisiGrid/VisiGrid), a local-first spreadsheet and data analysis tool.

</div>

---

## Getting Started

<a href="https://snapcraft.io/visigrid"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install visigrid
```

Open VisiGrid from your app launcher. Run `visigrid.vgrid --help` to see the CLI commands.

## Configure

There are no `snap set` options.

## Limitations

- The editor and CLI can access files in visible directories in your home. For removable drives, run `sudo snap connect visigrid:removable-media`.
- The CLI cannot use the host's AI tools or `pdftotext` for PDF statement import.

## Build

```bash
git clone https://github.com/sidalit/visigrid-snap.git
cd visigrid-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/visigrid-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/VisiGrid/VisiGrid/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/visigrid-snap/blob/main/LICENSE).
