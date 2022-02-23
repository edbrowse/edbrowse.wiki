These functions count the matches for a regular expression in the current buffer.

    #Count matches
    #usage: <match <regular expression>
    #This function uses buffer 999 for temporary storage.
    function:match {
    db0
    #Use global substitutions so that we can call the function with no arguments to count the matches of the remembered search string.
    sg+
    w999
    e999
    ,s/~0/&\n/gf
    v/~0/d
    =
    bw
    eret
    q999
    }

    #Count case-insensitive matches
    #usage: <imatch <regular expression>
    #This function uses buffer 999 for temporary storage.
    function:imatch {
    db0
    #Use global substitutions so that we can call the function with no arguments to count the matches of the remembered search string.
    sg+
    w999
    e999
    ,s/~0/&\n/igf
    v/~0/id
    =
    bw
    eret
    q999
    }
