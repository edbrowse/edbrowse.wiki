APT is a packaging tool usually available on Debian and on systems based on Debian.
You can use these functions to manage APT packages.

    # Search the apt cache.
    # usage: <aptsearch <keywords>
    function+aptsearch {
    db0
    etmp
    r !apt-cache search ~0
    f apt-cache search ~0
    1
    if(?) {
    p no results
    }
    }

    # Show apt package information.
    # usage: <aptshow [<package name>]
    function+aptshow {
    db0
    etmp
    [ ~0 = ]
    if(*) {
    r+1@.
    if(*) {
    s/ .*//f
    if(*) {
    }
    var package=$(:EB_DOT)
    d
    } else {
    var package=
    }
    } else {
    var package=~0
    }
    [ $(package) = ]
    if(*) {
    p specify a package
    } else {
    r !apt-cache show $(package)
    f apt-cache show $(package)
    var package=clear
    H-
    sw+
    /Description/
    }
    }

    # Install apt package.
    # usage: <aptinstall [<package name>]
    function+aptinstall {
    db0
    [ ~0 = ]
    if(*) {
    etmp
    r+1@1
    if(*) {
    s/^Package: *//f
    if(?) {
    d
    r+1@.
    s/ .*//f
    if(*) {
    }
    }
    var package=$(:EB_DOT)
    d
    } else {
    var package=
    }
    up
    } else {
    var package=~0
    }
    [ $(package) = ]
    if(*) {
    p specify a package
    } else {
    db1
    !sudo apt-get -q install $(package)
    var package=clear
    }
    }

    # Update apt packages.
    # usage: <aptupdate [<package name>]
    function+aptupdate {
    db1
    !sudo apt-get -q update && sudo apt-get -q upgrade && sudo apt autoremove
    }