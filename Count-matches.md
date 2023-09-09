These functions count the matches for a regular expression in the current buffer or the current line.

The function `match`  counts all matches.

The function `lmatch`  counts the lines with at least 1 match.

The function `dotmatch`  counts matches in the current line.

The function `countmatch` makes a copy of the buffer from the current line to the last line and, at the beginning of each of these lines, writes the number of matches in that line.
Use the `^` or `up` commands to return to the original buffer.

For example, `<countmatch .` writes the number of characters in the line at the beginning of each line.
Use `W !sort -g` to sort the lines by the count.

Use the `ci` command to control whether the functions are case sensitive.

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
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    etmp
    f temporary buffer for function match to use
    M0
    kz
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
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    etmp
    f temporary buffer for function lmatch to use
    M0
    kz
    g/~0/f .w/temporary buffer for function lmatch to use@$
    'zX
    e/temporary buffer for function lmatch to use
    =
    bw
    eret
    q/temporary buffer for function lmatch to use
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
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    etmp
    f temporary buffer for function dotmatch to use
    M0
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

    # Count matches for each line.
    # usage: <countmatch <regular expression>
    function+countmatch {
    db0
    H-
    sw+
    e/temporary buffer for function countmatch to use
    if(*) {
    eret
    ebvar-
    !echo temporary buffer already exists
    } else {
    # Use global substitutions so that we can call the function with no arguments to use the remembered search string.
    sg+
    enew
    f temporary buffer for function countmatch to use
    M0
    ;w/temporary buffer for function countmatch to use@$
    if(*) {
    enew
    f countmatch ~0
    r/temporary buffer for function countmatch to use
    #e/temporary buffer for function countmatch to use
    #bw
    #eret
    1X
    while(*) {
    .w/temporary buffer for function countmatch to use@0
    e/temporary buffer for function countmatch to use
    s/~0/&\n/gf
    if(*) {
    ;d
    s/.*/%line/f
    } else {
    ,c
    0
    .
    }
    bw
    eret
    -r/temporary buffer for function countmatch to use@.
    J
    +X
    }
    bw
    1
    } else {
    h
    }
    q/temporary buffer for function countmatch to use
    }
    }
