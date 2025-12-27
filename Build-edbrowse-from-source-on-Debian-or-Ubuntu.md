Commands to type at the terminal begin "$ ".
Do not type "$ ". This is only here to help distinguish between commands and comments.

## Install packages

Before installing packages, it is a good idea to update the package list:

`$ sudo apt -qq update`

Install the `git` version control system:

`$ sudo apt -q install git`

Install GNU Make:

`$ sudo apt -q install make`

Install the GCC compiler:

`$ sudo apt -q install gcc`

Install packages that `quickjs-ng` uses:

`$ sudo apt -q install cmake`

Install packages that `edbrowse` uses:

`$ sudo apt -q install pkgconf`

On Ubuntu 22.04, this package is called `pkg-config-x86-64-linux-gnux32`.
On Ubuntu 24.04, this package is called `pkg-config`.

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

## Update `edbrowse`

Update the package list:

`$ sudo apt -qq update`

Upgrade installed packages:

`$ sudo apt -q upgrade`

Change to the `quickjs` subdirectory:

`$ cd quickjs`

Get the latest files from the `quickjs-ng` repository:

`$ git pull`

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

`$ CPPFLAGS=-DQ_NG=1 QUICKJS_LIB_NAME=qjs QUICKJS_INCLUDE=$PWD/../quickjs QUICKJS_LIB=$PWD/../quickjs/build make`

`$ sudo make install`

Return to the parent directory:

`$ cd ..`

Start edbrowse:

`$ edbrowse`