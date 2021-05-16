# Beginner's guide to building edbrowse from source on 32-bit Ubuntu Mate 18.04

Commands to type at the terminal begin "$ ". Do not type "$ ". This is only here to help distinguish between commands and comments.

## Install packages

Before installing packages, it is a good idea to update the package list:

`$ sudo apt update`

Install the GCC compiler:

`$ sudo apt install gcc`

Install the git version control system:

`$ sudo apt install git`

Install packages that edbrowse uses:

`$ sudo apt install curl`
`$ sudo apt install libpcre3-dev`
`$ sudo apt install libreadline-dev`
`$ sudo apt install unixodbc-dev`

Install the packages that we need to build tidy-html5:

`$ sudo apt install build-essential`
`$ sudo apt install cmake`
`$ sudo apt install xsltproc`

## Build and install tidy-html5

Create a copy of the files in the tidy-html5 repository:

`$ git clone git://github.com/htacg/tidy-html5`

Change to the tidy-html/build/cmake subdirectory:

`$ cd tidy-html/build/cmake`

Use the cmake command to start building tidy-html5:

`$ cmake ../..`

Use the make command to continue building tidy-html5:

`$ make`

Install the newly built tidy-html5 package:

`$ sudo make install `

Return to the parent directory:

`$ cd ../../..`

## Build and install quickjs

Create a copy of the files in the quickjs repository:

`$ git clone https://github.com/bellard/quickjs`

Change to the quickjs directory:

`$ cd quickjs`

Build quickjs:

`$ make`

Install quickjs:

`$ sudo make install`

Return to the parent directory:

`$ cd ..`

## Build and install edbrowse

Create a copy of the files in the edbrowse repository:

`$ git clone https://github.com/CMB/edbrowse`

Change to the edbrowse/src directory:

`$ cd edbrowse/src`

Build edbrowse:

`$ make BUILD_EDBR_ODBC=on`

Install edbrowse:

`$ make install`

Return to the parent directory:

`$ cd ../..`

Start edbrowse:

`$ edbrowse`
