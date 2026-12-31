# IntelligentView 2.1

**Image processing and analysis for science, on Windows and Linux.**

IntelligentView opens many images side by side and measures what is in them: from crystal lattices and cells to galaxies and satellite images. Filters, Fourier and wavelet transforms, graphs, neural networks and plug-ins for many fields are in one program, and all of it is computed on your own computer.

### [Download the newest version](https://github.com/bwyoon/IV-2.0/releases/latest)

![Color picture and profile of the galaxy M51, light of a galaxy, sunspots and star photometry](images/2-astronomy-dark.png)

## What it does

- **Files:** BMP, PNG, JPEG, TIFF, DICOM, FITS, PNM, raw data and tables of numbers
- **Processing:** filters, morphology, deconvolution, Fourier and wavelet transforms, color processing
- **Graphs:** profiles along lines and curves, cursors, peaks, curve fits and spectra; export as CSV, PNG, SVG and PDF
- **Deep learning:** super resolution, denoising, low-light enhancement, object detection, segmentation, text recognition and more. No image is sent anywhere.
- **Plug-ins:** astronomy, biology, materials science, optics, fluids, earth science, plants, medical images, inspection, chemistry and heritage. You can write your own in C, C++ or Python.
- **Works with AI programs (new in 2.1):** Claude Code, Claude Desktop and others can process and measure your images with IntelligentView. See [Use with an AI program](#use-with-an-ai-program).
- **Light and dark theme**

## Screenshots

### Materials science
Crystal lattice, diffraction rings with their indices, a surface in 3D, grain sizes and fiber diameters.

![Crystal lattice, diffraction rings, surface in 3D, grains and fiber diameters](images/1-materials.png)

### Profiles and graphs
Peaks along a line through a crystal lattice, their Fourier spectrum, a curve fitted between two cursors, and the red, green and blue values along a curve.

![Profiles with peaks, Fourier spectrum, curve fit and color profile](images/3-profiles-and-graphs.png)

### Biology and deep learning
Cell nuclei found and counted by a neural network, the branches of a neuron, and the separated stains of a tissue section.

![Cell nuclei, neuron and separated stains of a tissue section](images/4-biology.png)

### Earth science and fluids
Satellite image with its vegetation index, mountains in 3D and as a relief with contour lines, and the flow around a vortex.

![Satellite image, vegetation index, mountains in 3D, relief and flow field](images/5-earth-and-flow-dark.png)

## Installing

| System | File |
|---|---|
| Windows 10 (22H2) or 11, 64-bit | [`IntelligentView-2.1.0-windows-x64.msi`](https://github.com/bwyoon/IV-2.0/releases/tag/v2.1.0) |
| Linux, 64-bit PC (x86-64), glibc 2.34 or newer, such as Ubuntu 22.04 | [`IntelligentView-2.1.0-linux-x64.zip`](https://github.com/bwyoon/IV-2.0/releases/tag/v2.1.0) |

**Windows:** double-click the `.msi` file and follow the pages. If "Windows protected your PC" appears, choose "More info" > "Run anyway": the program is not signed.

**Linux:**

    unzip IntelligentView-2.1.0-linux-x64.zip
    cd IntelligentView-2.1.0-linux-x64
    ./IntelligentView

Python, NumPy, the neural networks and sample images are included.

## Use with an AI program

New in 2.1. An AI program which knows the Model Context Protocol (MCP), such as Claude Code or Claude Desktop, can use IntelligentView as a tool. You say what you want to know; the AI opens the images, processes and measures them, and looks at the marked picture. The numbers come from IntelligentView, not from the AI. For example:

- "Count the particles in sem01.tif, 1 pixel is 2.5 nm, and show me the marked picture."
- "Do the same for all images of the folder and write a table."
- "How far has the sample moved between a.tif and b.tif?"

**Setting it up.** Name the folder with your images. Claude Code on Windows:

    claude mcp add intelligentview -- "C:\Program Files\IntelligentView\IntelligentView.exe" --mcp --folder D:\images

Claude Code on Linux:

    claude mcp add intelligentview -- /path/to/IntelligentView --mcp --folder /path/to/images

Claude Desktop on Windows, in `claude_desktop_config.json`:

```json
{"mcpServers": {"intelligentview": {
    "command": "C:\\Program Files\\IntelligentView\\IntelligentView.exe",
    "args": ["--mcp", "--folder", "D:\\images"]}}}
```

**With the open window.** Choose **Plug-In > Allow AI connection** in IntelligentView, then ask for example: "Connect to my IntelligentView window and count the particles in the part which I have selected." Results open as new windows. The status bar shows the connection, and one click ends it. The permission is off after every start.

**Your images and your data**

- The AI can read and write files only in the folder which you name, and images in the window only while you allow the connection. It never replaces an image file which it opened, and it cannot change or close the images in your window.
- What the AI program is shown goes to its provider: numbers, file names, recognized text and pictures. With `--no-pictures` it gets no pictures.
- Look at the marked pictures: unsuitable parameters give exact numbers of the wrong things.

## License

Author: Bokwon Yoon, PhD

Free for non-commercial use, such as research, teaching and private use. **For commercial use, contact the author** at https://github.com/bwyoon/IV-2.0/issues.

The functions for medical images are for research and teaching, not for diagnosis.

## Image credits

The screenshots show sample images of others, processed with IntelligentView:

- **Crystal lattice** (materials, graphs): "HrtemMg" by Klingm01, Wikimedia Commons, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **Grains** (materials): computed from "Ferritgefüge" by Eisenbeisser, Wikimedia Commons, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)
- **Galaxies and stars:** Sloan Digital Sky Survey, from NASA SkyView; **sun:** NASA/SDO, HMI science team
- **Satellite image:** contains modified Copernicus Sentinel data 2023; **mountains:** Terrain Tiles on AWS (Mapzen), from SRTM (NASA, USGS) and other public height data

The other images are in the public domain, CC0 or without known restrictions, or were simulated.
