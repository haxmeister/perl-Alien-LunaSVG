# Alien::LunaSVG

Find or build the native LunaSVG library for Perl XS distributions.

LunaSVG turns SVG images into pixels. This module supplies its C++ headers and
libraries. It does not provide Perl bindings for drawing SVG images.

## Install

    cpanm ExtUtils::MakeMaker Alien::Build::MM
    cpanm --installdeps .
    perl Makefile.PL
    make
    make test
    make install

Use a C compiler and a C++17 compiler. Source builds need CMake 3.15 or
newer. No display server or OpenGL library is required.

The module finds LunaSVG 3.5.0 with pkg-config. If it cannot find that
version, it builds the pinned release, including the bundled PlutoVG
library. Both libraries are built as static, position-independent code.

To force a source build, set ALIEN_INSTALL_TYPE=share before configuring.
To require a system installation, set ALIEN_INSTALL_TYPE=system. Use
PKG_CONFIG_PATH for libraries installed in a custom location.

## Use from Perl

    use Alien::LunaSVG;
    print Alien::LunaSVG->version, "\n";
    print Alien::LunaSVG->cflags, "\n";
    print Alien::LunaSVG->libs, "\n";

For CMake source builds, add Alien::LunaSVG->dist_dir to CMAKE_PREFIX_PATH
when install_type is share. Use find_package(lunasvg CONFIG REQUIRED) and
link to lunasvg::lunasvg. Its CMake package also finds PlutoVG.

The tests compile and link a small C++ XS module and check the actual
pixels produced by rendering an SVG image.

## License

MIT. See LICENSE. Native library license notices are installed with the
bundled build.
