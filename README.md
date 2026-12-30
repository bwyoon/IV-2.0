# IntelligentView 2.0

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
| Windows 10 (22H2) or 11, 64-bit | [`IntelligentView-2.0.1-windows-x64.msi`](https://github.com/bwyoon/IV-2.0/releases/tag/v2.0.1) |
| Linux, 64-bit PC (x86-64), glibc 2.34 or newer, such as Ubuntu 22.04 | [`IntelligentView-2.0.1-linux-x64.zip`](https://github.com/bwyoon/IV-2.0/releases/tag/v2.0.1) |

**Windows:** double-click the `.msi` file and follow the pages. If "Windows protected your PC" appears, choose "More info" > "Run anyway": the program is not signed.

**Linux:**

    unzip IntelligentView-2.0.1-linux-x64.zip
    cd IntelligentView-2.0.1-linux-x64
    ./IntelligentView

Python, NumPy, the neural networks and sample images are included.

## License

Free for non-commercial use, such as research, teaching and private use. **For commercial use, contact the author** at https://github.com/bwyoon/IV-2.0/issues.

The functions for medical images are for research and teaching, not for diagnosis.

## Image credits

The screenshots show sample images of others, processed with IntelligentView:

- **Crystal lattice** (materials, graphs): "HrtemMg" by Klingm01, Wikimedia Commons, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **Grains** (materials): computed from "Ferritgefüge" by Eisenbeisser, Wikimedia Commons, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)
- **Galaxies and stars:** Sloan Digital Sky Survey, from NASA SkyView; **sun:** NASA/SDO, HMI science team
- **Satellite image:** contains modified Copernicus Sentinel data 2023; **mountains:** Terrain Tiles on AWS (Mapzen), from SRTM (NASA, USGS) and other public height data

The other images are in the public domain, CC0 or without known restrictions, or were simulated.
