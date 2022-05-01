These functions search for a regular expression in the buffer in the current session (without wrapping) and search the buffer in the next or previous session when they fail to find a match in the buffer in the current session. The functions `next` and `nexti` search forward. The functions `prev` and `previ` search backward. The functions `next` and `prev` are case sensitive. The functions `nexti` and `previ` are case insensitive.

    # Find the next match across sessions
    # usage: <next <regular expression>
    # This function uses the label z.
    function+next {
    db0
    H-
    sg+
    sw-
    kz
    /~0/f
    while(?) {
    'zX
    e+
    sw+
    kz
    $X
    /~0/f
    }
    }

    # Find the previous match across sessions
    # usage: <prev <regular expression>
    # This function uses the label z.
    function+prev {
    db0
    H-
    sg+
    sw-
    kz
    ?~0?f
    while(?) {
    'zX
    e-
    sw+
    kz
    1X
    ?~0?f
    }
    }

    # Find the next match case insensitively across sessions
    # usage: <nexti <regular expression>
    # This function uses the label z.
    function+nexti {
    db0
    H-
    sg+
    sw-
    kz
    /~0/if
    while(?) {
    'zX
    e+
    sw+
    kz
    $X
    /~0/if
    }
    }

    # Find the previous match case insensitively across sessions
    # usage: <previ <regular expression>
    # This function uses the label z.
    function+previ {
    db0
    H-
    sg+
    sw-
    kz
    ?~0?if
    while(?) {
    'zX
    e-
    sw+
    kz
    1X
    ?~0?if
    }
    }