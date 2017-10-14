# Build targets

* `make help` - list all available make targets
* `make src-zip` - create source ZIP archive in current directory **with all submodules**
* `make src-tar` - create source TAR GZ archive in current directory **with all submodules**
* `make ceammc_pddoc` - update **pddoc** documentation. Note: [pddoc](https://github.com/uliss/pddoc) should be installed
* `make ceammc_pddoc_format` - reformat **pddoc** files with xmllint.
* `make ceammc_completion` - update auto-completion list
* `make ceammc_cppcheck` - run cppcheck for ceammclib sources (exclude PureData checks). Note: [cppcheck](http://cppcheck.sourceforge.net/) should be installed
* `make icons` - regenerate icons from SVG files. Should be called only if imagemagick and inkscape installed

**macosx only**
* `make app` - build application bundle in *dist* directory: dist/Pd-ceammc-DATE.app 
* `make dmg` - build application distribution image

**linux only**
* `make package` - build debian or rpm package

# cmake configure

* `-DCMAKE_C_COMPILER=XXX` - set C compiler
* `-DCMAKE_CXX_COMPILER=XXX` - set C++ compiler
* `-DCMAKE_INSTALL_PREFIX=PATH` - set install prefix, if using make install
* `-DWITH_FFTW=ON` - try to use fftw3 library
* `-DFFTW_ROOT=PATH` - fftw root directory containing *include/* and *lib/* subdirectories 
* `-DLIBSNDFILE_ROOT=PATH` - specify libsndfile root directory, that contains both include/sndfile.h ans lib/libsndfile
* `-DWITH_PORTAUDIO=ON` - build with Portaudio support

**macosx only**
* `-DARCH=` - set target architecture. Possible values are: **i686**, **x86_64** or **i686;x86_64** for building universal binary

**linux only**
* `-DWITH_ALSA=ON` - build with ALSA sound backend
* `-DWITH_OSS=ON` - build with OSS sound backend