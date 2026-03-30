<p align="center">
  <img src="images/banner.png" alt="UV Bakery Banner" width=450/>
</p>

# UV Bakery

A Cinema 4D plugin to bake/export UV layouts to customisable RGBA images or Cryptomatte EXRs.

Cryptomatte allows you select the specific UV islands/polygons and work over it in softwares like After Effects & Nuke (or any software which supports cryptomatte).

An example use case is when you want to design a label/texutre/decal for a specific area of a 3D model which you have seperated in UV. Softwares like Substance Painter can already do it but its not always handy when you have yo work with small changes. <br>
With UV Bakery you can simply export the UV and design over it using any graphics software!

<p align="center">
  <img src="images/sample_exports/UVBakery_source_to_outputs.png" alt="Sample To Outputs" width=1440/>
</p>

<br>
<h3 align="center">
  ✦ Purchase & More Info → <a href="https://oblvyn.gumroad.com/l/octane_decal_importer"><u>GUMROAD</u></a> ✦
</h3>
<br>

## Features

<p align="center">
  <img src="images/uv-bakery_dialog_rgba.png" alt="Dialog RGBA" height=350/>
  <img src="images/uv-bakery_dialog_cryptomatte.png" alt="Dialog RGBA" height=350/>
</p>



- Export the selected UVW tag as **PNG (RGB / RGBA)** or **Cryptomatte EXR**
- Custom resolution
- UV island support (a toggle to export by islands or polygons)
- Basic fill options for RGBA image (fill color, outline color + thickness)
- Transparent background option
- Anti-aliased output (2x / 4x SSAA)

<br>

## Installation

1. Purchase and download from [Gumroad](https://oblvyn.gumroad.com/l/octane_decal_importer)

2. Extract the folder into your C4D plugins folder:
    
    eg. `Maxon\Cinema 4D <your_version>\Plugins`

3. Run the plugin from:
    
    `Extensions > UV Bakery`

4. You can also add as shortcut using c4d's Command Manager ...

    `Window > Customization > Command Manager (Shift + F12)`

    Search '`UV Bakery`' then Drag & Drop to your layout.

<br>

## First Run (IMPORTANT)

The plugin installs the following required libraries automatically to a `libs` folder in the plugin's local directory.

- Pillow
- OpenEXR
- numpy

If by any means it fails to install the libraries (or get any error message when running the plugin) you can try manually downloading the libs files based on your Cinema 4D version from [HERE.](https://github.com/M-Jigar/UVBakery-C4D/tree/main/lib_bundles) <br>
Paste/Extract them into the plugin's libs folder. (create one if not present)

<br>

## Usage

1. Select **UVW Tag** of an object.
2. Run **UV Bakery**
3. Adjust settings
4. Export

<br>

## Troubleshooting

**Nothing happens on export**
- Make sure UVW tag is selected

**Lib install failed**
- Restart C4D
- Check internet
- Install manually in `/libs` (refer to [First Run](#FirstRun(IMPORTANT)))

<br>

## Support

If something breaks or behaves unexpectedly, open an issue in this repo or reach out to my [Email](jagfrost2002@gmail.com).

This is a paid plugin and this repository is for distribution and support purposes only.  
See `LICENSE` for details.

<br>
<h3 align="center">
  ✦ Purchase & More Info → <a href="https://oblvyn.gumroad.com/l/octane_decal_importer"><u>GUMROAD</u></a> ✦
</h3>
<br>
