This simple function writes the URL (or file name) of the current buffer to another buffer. When writing to a buffer in another session, the function writes the URL after the current line.

    # Write the current URL
    # usage <u [<session>]
    function+u {
    db0
    H-
    ebvar+
    !true
    ebvar-
    bw
    enew
    r !echo "$EB_BASE"
    bw
    w~0@.
    if(*) {
    ^
    } else {
    w~0
    if(*) {
    ^
    }
    }
    }