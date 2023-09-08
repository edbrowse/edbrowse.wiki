These functions count the matches for a regular expression in the current buffer or the current line.

The functions `match` and `matchi` count all matches.
The functions `lmatch` and `lmatchi` count the lines with at least 1 match.
The functions `dotmatch` and `dotmatchi` count matches in the current line.

The functions `match`, `lmatch`, and `dotmatch` are case sensitive.
The functions `matchi`, `lmatchi`, and `dotmatchi` are case insensitive.

    # Count matches.
    # usage: <match <regular expression>
    # This function uses the label z.
    function:match {
    db0
    H-
    sw+
    e/temporary buffer for function match to use
    if(*) {
    eret
    ebvar-
    !echo temporary buffer already exists
    } else {
    etmp
    f temporary buffer for function match to use
    M0
    kz
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    g/~0/f .w/temporary buffer for function match to use@$
    'zX
    e/temporary buffer for function match to use
    a
    
    .
    .g/~0/fd
    if(?) {
    d
    ,s/~0/&\n/gf
    v/~0/fd
    }
    =
    bw
    eret
    q/temporary buffer for function match to use
    }
    }

    # Count case-insensitive matches.
    # usage: <matchi <regular expression>
    # This function uses the label z.
    function:matchi {
    db0
    H-
    sw+
    e/temporary buffer for function matchi to use
    if(*) {
    eret
    ebvar-
    !echo temporary buffer already exists
    } else {
    etmp
    f temporary buffer for function matchi to use
    M0
    kz
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    g/~0/if .w/temporary buffer for function matchi to use@$
    'zX
    e/temporary buffer for function matchi to use
    a
    
    .
    .g/~0/ifd
    if(?) {
    d
    ,s/~0/&\n/igf
    v/~0/ifd
    }
    =
    bw
    eret
    q/temporary buffer for function matchi to use
    }
    }

    # Count lines that match.
    # usage: <lmatch <regular expression>
    # This function uses the label z.
    function:lmatch {
    db0
    H-
    sw+
    e/temporary buffer for function lmatch to use
    if(*) {
    eret
    ebvar-
    !echo temporary buffer already exists
    } else {
    etmp
    f temporary buffer for function lmatch to use
    M0
    kz
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    g/~0/f .w/temporary buffer for function lmatch to use@$
    'zX
    e/temporary buffer for function lmatch to use
    =
    bw
    eret
    q/temporary buffer for function lmatch to use
    }
    }

    # Count lines that match case insensitively.
    # usage: <lmatchi <regular expression>
    # This function uses the label z.
    function:lmatchi {
    db0
    H-
    sw+
    e/temporary buffer for function lmatchi to use
    if(*) {
    eret
    ebvar-
    !echo temporary buffer already exists
    } else {
    etmp
    f temporary buffer for function lmatchi to use
    M0
    kz
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    g/~0/if .w/temporary buffer for function lmatchi to use@$
    'zX
    e/temporary buffer for function lmatchi to use
    =
    bw
    eret
    q/temporary buffer for function lmatchi to use
    }
    }

    # Count matches in the current line.
    # usage: <dotmatch <regular expression>
    function:dotmatch {
    db0
    H-
    sw+
    e/temporary buffer for function dotmatch to use
    if(*) {
    eret
    ebvar-
    !echo temporary buffer already exists
    } else {
    etmp
    f temporary buffer for function dotmatch to use
    M0
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    .w/temporary buffer for function dotmatch to use@$
    e/temporary buffer for function dotmatch to use
    s/~0/&\n/gf
    d
    =
    bw
    eret
    q/temporary buffer for function dotmatch to use
    }
    }

    # Count case-insensitive matches in the current line.
    # usage: <dotmatchi <regular expression>
    function:dotmatchi {
    db0
    H-
    sw+
    e/temporary buffer for function dotmatchi to use
    if(*) {
    eret
    ebvar-
    !echo temporary buffer already exists
    } else {
    etmp
    f temporary buffer for function dotmatchi to use
    M0
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    .w/temporary buffer for function dotmatchi to use@$
    e/temporary buffer for function dotmatchi to use
    s/~0/&\n/igf
    d
    =
    bw
    eret
    q/temporary buffer for function dotmatchi to use
    }
    }
