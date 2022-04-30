These functions count the matches for a regular expression in the current buffer. The functions `match` and `matchi` count all matches. The functions `lmatch` and `lmatchi` count the lines with at least 1 match. The functions `match` and `lmatch` are case sensitive. The functions `matchi` and `lmatchi` are case insensitive.

    # Count matches
    # usage: <match <regular expression>
    # This function uses buffer 999 for temporary storage.
    function:match {
    db0
    H-
    # Use global substitutions so that we can call the function with no arguments to count the matches of the remembered search string.
    sg+
    w999
    e999
    ,s/~0/&\n/gf
    v/~0/fd
    =
    bw
    eret
    q999
    }

    # Count case-insensitive matches
    # usage: <matchi <regular expression>
    # This function uses buffer 999 for temporary storage.
    function:matchi {
    db0
    H-
    # Use global substitutions so that we can call the function with no arguments to count the matches of the remembered search string.
    sg+
    w999
    e999
    ,s/~0/&\n/igf
    v/~0/ifd
    =
    bw
    eret
    q999
    }

    # Count lines that match
    # usage: <lmatch <regular expression>
    # This function uses buffer 999 for temporary storage.
    function:lmatch {
    db0
    H-
    # Use global substitutions so that we can call the function with no arguments to count the lines that match the remembered search string.
    sg+
    w999
    e999
    v/~0/fd
    =
    bw
    eret
    q999
    }

    # Count lines that match case insensitively
    # usage: <lmatchi <regular expression>
    # This function uses buffer 999 for temporary storage.
    function:lmatchi {
    db0
    H-
    # Use global substitutions so that we can call the function with no arguments to count the lines that match the remembered search string.
    sg+
    w999
    e999
    v/~0/ifd
    =
    bw
    eret
    q999
    }