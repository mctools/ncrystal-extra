<p>
  <a href="https://github.com/mctools/ncrystal-logo">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mctools/ncrystal-logo/main/svg/ncrystal-logo-dark.svg">
      <img alt="NCrystal logo" src="https://raw.githubusercontent.com/mctools/ncrystal-logo/main/svg/ncrystal-logo.svg" width="420">
    </picture>
  </a>
</p>

# ncrystal-extra

Repository with extra resources related to NCrystal
(https://github.com/mctools/ncrystal). This includes utilities and data files
which are for various reasons not suitable for inclusion in the main NCrystal
repository. Examples of what is eventually planned to include here are:

* Data files which are validated, but very large and of limited interest to most users.
* Experimental data files which are incomplete or not validated.
* Various utilities and scripts which are a bit rough around the edges.

## Plugins

The [pypkgs/](pypkgs/) directory holds data-only NCrystal plugins, which are
also available on PyPI:

| Plugin | Content | Install |
|---|---|---|
| [WaterData](pypkgs/ncrystal-plugin-WaterData) | NCMAT files for light and heavy water at many temperatures | `pip install ncrystal-plugin-WaterData` |
| [UraniumOxideData](pypkgs/ncrystal-plugin-UraniumOxideData) | NCMAT files for uranium dioxide (UO2), optimised for various temperatures | `pip install ncrystal-plugin-UraniumOxideData` |
| [NXSData](pypkgs/ncrystal-plugin-NXSData) | The .nxs files of the former nxslib plugin (needs NCrystal 5.0.0 or later) | `pip install ncrystal-plugin-NXSData` |

After installation, the files are available to NCrystal as
`plugins::<PluginName>/<filename>`, e.g.
`plugins::WaterData/LiquidHeavyWaterD2O_T350.0K.ncmat`. Use `nctool --browse`
to list them.

## Data files

The [data/](data/) directory holds the files themselves, in
[validated/](data/validated/) and [unvalidated/](data/unvalidated/)
subdirectories (see [data/README.md](data/README.md)).
