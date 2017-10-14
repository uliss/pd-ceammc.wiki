# Build targets

* `make help` - list all available make targets
* `make src-zip` - create source ZIP archive in current directory **with all submodules**
* `make src-tar` - create source TAR GZ archive in current directory **with all submodules**
* `make ceammc_pddoc` - update **pddoc** documentation. Note: [pddoc](https://github.com/uliss/pddoc) should be installed
* `make ceammc_pddoc_format` - reformat **pddoc** files with xmllint.
* `make ceammc_completion` - update auto-completion list
* `make ceammc_cppcheck` - run cppcheck for ceammclib sources (exclude PureData checks). Note: [cppcheck](http://cppcheck.sourceforge.net/) should be installed
* `make icons` - regenerate icons from SVG files. Should be called only if imagemagick and inkscape installed

# cmake configure

* `-DWITH_FFTW=ON` - try to use fftw3 library
* `-DLIBSNDFILE_ROOT=PATH` - specify libsndfile root directory, that contains both include/sndfile.h ans lib/libsndfile