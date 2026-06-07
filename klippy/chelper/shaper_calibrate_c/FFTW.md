# FFTW for the C shaper_calibrate

The prebuilt FFTW static libraries are not shipped here. FFTW is GPL-licensed, and shipping its compiled object code without the corresponding FFTW source would be the same GPL gap this project exists to call out. The C shaper_calibrate sources, the Makefile, and the auto_*.sh build scripts are kept; you supply FFTW.

This C-accelerated shaper_calibrate is optional. Klipper's stock NumPy-based shaper_calibrate works without it.

To build it:

1. Provide FFTW: install your distro package (apt install libfftw3-dev, which gives libfftw3.a), or build FFTW from https://www.fftw.org/ for your target.
2. Point the Makefile or the matching auto_*.sh at that libfftw3.a and build for your architecture.
