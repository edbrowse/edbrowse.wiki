    These functions count the matches for a regular expression in the current buffer or the current line.
    Use the `ci` command to control whether the searches are case sensitive.

    The function `match`  counts all matches.

    The function `lmatch`  counts the lines with at least 1 match.

    The function `dotmatch`  counts matches in the current line.

    The function `mc` makes a copy of the buffer from the current line to the last line and, at the beginning of each of these lines, writes the number of matches in that line.
    Use the `^` or `up` commands to return to the original buffer.
    For example, `<mc .` writes the number of characters in the line at the beginning of each line.

    The function `sortmc`:

    * makes a copy of the buffer
    * at the beginning of each lline, writes the number of matches in that line and the line number
    * sorts the lines by the number of matches

    Use the `^` or `up` commands to return to the original buffer.
    For example, `<sortmc \S+` sorts the lines by the number of words in each line.

    # Count matches.
    # usage: <match [regular expression]
    function:match {
    db0
    H-
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    etmp
    r+1
    a:
    .g/~0/fd
    if(*) {
    v/~0/d
    =
     } else {
    d
    var lines=$(:EB_LINES)
    ,s/~0/&\n/gf
    p $(:EB_LINES-lines)
    var lines=clear
    }
    ^
    }

    # Count lines that match.
    # usage: <lmatch [regular expression]
    function:lmatch {
    db0
    H-
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    etmp
    r+1
    v/~0/d
    =
    ^
    }

    # Count matches in the current line.
    # usage: <dotmatch [regular expression]
    function:dotmatch {
    db0
    H-
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    etmp
    r+1@.
    a:
    .g/~0/fd
    if(*) {
    v/~0/d
     } else {
    d
    ,s/~0/&\n/gf
    d
    }
    =
    ^
    }

    # Count matches for each line.
    # usage: <mc [regular expression]
    function:mc {
    db0
    H-
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    etmp
    r+1@;
    a:
    .g/~0/fd
    if(*) {
    v/~0/s/^/0 /f
    g/~0/s/^/1 /f
     } else {
    d
    1X
    while(*) {
    etmp
    r+1@.
    ,s/~0/&\n/gf
    d
    var matches=$(:EB_LINES)
    ^
    s/^/$(matches) /f
    +X
    }
    var matches=clear
    }
    f mc ~0
    1
    }

    # Sort lines by match count.
    # usage: <sortmc [regular expression]
    function:sortmc {
    db0
    H-
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    etmp
    r+1
    a:
    .g/~0/fd
    if(*) {
    v/~0/s/^/0 %line /f
    g/~0/s/^/1 %line /f
     } else {
    d
    1X
    while(*) {
    etmp
    r+1@.
    ,s/~0/&\n/gf
    d
    var matches=$(:EB_LINES)
    ^
    s/^/$(matches) %line /f
    +X
    }
    var matches=clear
    }
    W !sort -gs
    f sortmc ~0
    1
    }