These functions search for a regular expression in the current buffer (without wrapping) and search the next or previous buffer when they fail to find a match in the current buffer. The functions `next` and `nexti` search forward. The functions `prev` and `previ` search backward. The functions `next` and `prev` are case sensitive. The functions `nexti` and `previ` are case insensitive.

    # Find the next match across buffers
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

    # Find the previous match across buffers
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

    # Find the next match case insensitively across buffers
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

    # Find the previous match case insensitively across buffers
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
