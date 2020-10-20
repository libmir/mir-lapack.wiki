[mir-blas](https://github.com/libmir/mir-blas) requires a library with CBLAS ABI. [mir-lapack](https://github.com/libmir/mir-lapack) requires a library with LAPACK ABI. Almost all LAPACK and CBLAS implementations require BLAS ABI.

The default library for Posix systems that combines all ABIs is [OpenBLAS](https://github.com/xianyi/OpenBLAS).
Intel MKL is default in Windows.

Note, that OpenBLAS may be compiled without CBLAS and/or LAPACK API. Check that arguments for `make` contain `NO_CBLAS=0` and `NO_LAPACK=0`.

Intel MKL is free to use, but it requires registration to download.

The following instruction uses SDL format for dub configurations.

### Windows + [Intel MKL](https://software.intel.com/en-us/mkl)

Both 32bit and 64bit executables can be built with both DMD and LDC.
To build 32bit executable with DUB and DMD `x86_mscoff` architecture must be specified:
```sh
$ dub build --arch=x86_mscoff ...
```

There are predefined configuration for Intel MKL. For example, single thread, LP, static:

```sdl
# in dub.sdl
subConfiguration "mir-lapack" "mkl-sequential"
```
or, if `mir-lapack` is not used

```sdl
# in dub.sdl
subConfiguration "mir-blas" "mkl-sequential"
```

[Library path](https://msdn.microsoft.com/ru-ru/library/1xhzskbe.aspx) may need to be specified for MSVC linker.
Mir uses default installation paths, but it may be overridden. 
```sdl
# in dub.sdl
lflags "/LIBPATH:<PATH_TO_REQUIRED_LIBS>"
```

See also [dub.sdl for mir-blas](https://github.com/libmir/mir-blas/blob/master/dub.sdl).


### Ubuntu
```sh
$ sudo apt install libopenblas-dev
```

The default configuration for `mir-blas` and `mir-lapack` is `"openblas"`

Note: Ubuntu Trusty and previous has deprecated OpenBLAS that may not have all required for you ABI. For deprecated ubuntu use `liblapack-dev` instead and add the following sub configuration in your project

```
# in dub.sdl
subConfiguration "mir-lapack" "blas"
```

or, if `mir-lapack` is not used

```
# in dub.sdl
subConfiguration "mir-blas" "blas"
```

### Arch Linux

Install the [openblas-lapack](https://aur.archlinux.org/packages/openblas-lapack/) package from the [AUR](https://aur.archlinux.org/).


### Linux with separate `libcblas`

If your Linux distribution setup has both `libblas` and `libcblas` then use
```sdl
# in dub.sdl
subConfiguration "mir-lapack" "threelib"
```

or, if `mir-lapack` is not used

```sdl
# in dub.sdl
subConfiguration "mir-blas" "twolib"
```

### macOS
Install OpenBLAS using [brew package manager](http://brew.io/).

```sh
$ brew install openblas
$ brew link openblas
```

or link with Apple Accelerate:

```sdl
# in dub.sdl
subConfiguration "mir-lapack" "blas"
```

or, if `mir-lapack` is not used

```sdl
# in dub.sdl
subConfiguration "mir-blas" "blas"
```

### Custom configuration

To specify your own libraries use: 

```sdl
# in dub.sdl
subConfiguration "mir-lapack" "zerolib"
libs "<YOUR_LIB1>" "<YOUR_LIB2>" ...
```
or, if `mir-lapack` is not used

```sdl
# in dub.sdl
subConfiguration "mir-blas" "zerolib"
libs "<YOUR_LIB1>" "<YOUR_LIB2>" ...
```
