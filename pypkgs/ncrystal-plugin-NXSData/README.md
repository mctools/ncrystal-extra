ncrystal-plugin-NXSData
=======================

Plugin for NCrystal (release 5 and later), which provides the `.nxs` data
files previously shipped with the nxslib plugin. NCrystal itself loads `.nxs`
files since release 5.0.0, so only the data files are needed.

After installation, use for instance `nctool --browse` to see the provided file
names. For instance, to use aluminium, one would use a cfg-string like
`"plugins::NXSData/Al_sg225.nxs"`.

The files were generated from files in the NCrystal standard library, and
only contain the crystal structures, atom data, and Debye temperatures of
those materials. The files in the standard library generally offer more
realistic modelling.
