These functions search for a regular expression in the current buffer (without wrapping) and search the next or previous buffer when they fail to find a match in the current buffer. The functions `next` and `nexti` search forward. The functions `prev` and `previ` search backward. The functions `next` and `prev` are case sensitive. The functions `nexti` and `previ` are case insensitive.

    # Find the next occurrence across buffers
    # usage: <next <regular expression>
    function+next {
    db0
    H-
    sg+
    sw-
    /~0/f
    while(?) {
    e+
    sw+
    $X
    /~0/f
    }
    }

    # Find the previous occurrence across buffers
    # usage: <prev <regular expression>
    function+prev {
    db0
    H-
    sg+
    sw-
    ?~0?f
    while(?) {
    e-
    sw+
    1X
    ?~0?f
    }
    }

    # Find the next occurrence case insensitively across buffers
    # usage: <nexti <regular expression>
    function+nexti {
    db0
    H-
    sg+
    sw-
    /~0/if
    while(?) {
    e+
    sw+
    $X
    /~0/if
    }
    }

    # Find the previous occurrence case insensitively across buffers
    # usage: <previ <regular expression>
    function+previ {
    db0
    H-
    sg+
    sw-
    ?~0?if
    while(?) {
    e-
    sw+
    1X
    ?~0?if
    }
    }
