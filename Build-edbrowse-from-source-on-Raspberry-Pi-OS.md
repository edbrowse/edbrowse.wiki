Commands to type at the terminal begin "$ ".
Do not type "$ ". This is only here to help distinguish between commands and comments.

## Install packages

Before installing packages, it is a good idea to update the package list:

`$ sudo apt -qq update`

Install the git version control system:

`$ sudo apt -q install git`

Install packages that `quickjs-ng` uses:

`$ sudo apt -q install cmake`

Install packages that `edbrowse` uses:

    $ sudo apt -q install libcurl4-openssl-dev
    $ sudo apt -q install libpcre2-dev
    $ sudo apt -q install libreadline-dev
    $ sudo apt -q install libssl-dev
    $ sudo apt -q install unixodbc-dev

## Build `quickjs-ng`

Create a copy of the files in the `quickjs-ng` repository:

`$ git clone --depth 1 https://github.com/quickjs-ng/quickjs`

Change to the `quickjs` subdirectory:

`$ cd quickjs`

Build `quickjs-ng`:

`$ make`

If this generates atomic-related errors, and it probably will, delete or comment out the following lines in `quickjs.c`:

    #include "quickjs-c-atomics.h"
    #define CONFIG_ATOMICS

For example:

    $ sed -i -e '/^#include "quickjs-c-atomics.h"$/d' -e '/^#define CONFIG_ATOMICS$/d' quickjs.c
    $ make

Return to the parent directory:

`$ cd ..`

## Build and install `edbrowse`

Create a copy of the files in the `edbrowse` repository:

`$ git clone --depth 1 https://github.com/edbrowse/edbrowse`

Change to the `edbrowse` subdirectory:

`$ cd edbrowse`

Build `edbrowse`:

`$ CPPFLAGS=-DQ_NG=1 QUICKJS_LIB_NAME=qjs QUICKJS_INCLUDE=$PWD/../quickjs QUICKJS_LIB=$PWD/../quickjs/build make`

Setting `Q_NG` to 1 tells `make` to assume that you are using `quickjs-ng`.
The value of `QUICKJS_LIB_NAME` is the name of the `quickjs-ng` library.
Setting this to `qjs` tells `make` to link `edbrowse` with the library file `libqjs.a`.
The value of `QUICKJS_INCLUDE` is the name of the directory that contains the `quickjs.h` header file.
The value of `QUICKJS_LIB` is the name of the directory that contains the `libqjs.a` static library file.

Install `edbrowse`:

`$ sudo make install`

Return to the parent directory:

`$ cd ..`

Start `edbrowse`:

`$ edbrowse`

If this gives a library linking error, reconfigure the dynamic linker run time bindings (you should not need to do this often):

`$ sudo ldconfig`

## Update `edbrowse`

Update the package list:

`$ sudo apt -qq update`

Upgrade installed packages:

`$ sudo apt -q full-upgrade`

Change to the `quickjs` subdirectory:

`$ cd quickjs`

Get the latest files from the `quickjs-ng` repository:

`$ git pull`

If you get errors because you edited `quickjs.c`, discard your changes, get the latest version, and make your changes again:

    $ git stash
    $ git stash drop
    $ sed -i -e '/^#include "quickjs-c-atomics.h"$/d' -e '/^#define CONFIG_ATOMICS$/d' quickjs.c

If no files have changed, you need not build `quickjs-ng` again.

If files have changed, build `quickjs-ng`:

`$ make`

Return to the parent directory:

`$ cd ..`

Change to the `edbrowse` subdirectory:

`$ cd edbrowse`

Get the latest files from the `edbrowse` repository:

`$ git pull`

If no files have changed, you need not build and install `edbrowse` again.

If files have changed, build and install `edbrowse`:

    $ CPPFLAGS=-DQ_NG=1 QUICKJS_LIB_NAME=qjs QUICKJS_INCLUDE=$PWD/../quickjs QUICKJS_LIB=$PWD/../quickjs/build make
    $ sudo make install

Return to the parent directory:

`$ cd ..`

Start `edbrowse`:

`$ edbrowse`