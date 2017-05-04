## MacOSX

## Linux

The following dependencies required:

- portaudio
- tcl/tk
- libsndfile
- libfftw

Now only installation from source code is supported:

```
git clone https://github.com/uliss/pure-data
git submodules init
git submodules update
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr/local ..
make
```

## Windows