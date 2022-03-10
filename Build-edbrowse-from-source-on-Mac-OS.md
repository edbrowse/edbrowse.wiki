These instructions assume you are using Homebrew to manage packages. You can get
it at [brew.sh](https://brew.sh/).

Before building edbrowse, you will need to install the following packages:

```shell
brew install pcre2 tidy-html5 unixodbc
```

Next, clone edbrowse and quickjs:

```shell
git clone https://github.com/CMB/edbrowse
git clone https://github.com/bellard/quickjs
```

Edbrowse needs to use a modified quickjs build. It comes with a fixup script
that will make theese modifications for you in the quickjs repo you just cloned.
Once you run the fixup script, you can build quickjs. There is no need to
install it, as edbrowse will statically link to it.

```shell
edbrowse/tools/quickjobfixup "${PWD}/quickjs"
(cd quickjs && make)
```

Since edbrowse uses dependencies that you just installed with Homebrew, you will
need to tell make where they are, as Homebrew doesn't put them in a standard
location on M1 Macs:

```shell
export CFLAGS="$(pkg-config --cflags-only-I libpcre2-8 odbc tidy)"
export CXXFLAGS="${CFLAGS}"
```

Finally, you can change to the src directory and build it:

```shell
cd edbrowse/src
make EDBR_BUILD_ODBC=on
```

The `make install` target doesn't currently work on Macs, but you can simply
`cp` edbrowse to somewhere on your path and run it. When you run it for the
first time, a config file will be created for you in `~/.ebrc`. At the minimum,
you will want to tell edbrowse the location of a file containing CA
certificates, so you can browse HTTPs sites securely. You can install the
`ca-certificates` formula and point to it:

```shell
brew install ca-certificates
echo "$(brew --prefix)/share/ca-certificates/cacert.pem"
```

The last command will output the location of `cacert.pem`. If your Homebrew
prefix is `/opt/homebrew`, the relevant line in `.ebrc` will look like this:

```
certfile=/opt/homebrew/share/ca-certificates/cacert.pem
```