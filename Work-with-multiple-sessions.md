These functions can help when working with multiple sessions.

# Edit multiple sessions in the same way

This function applies the same command to each session.

    # Apply command to all sessions.
    # usage: <all [<command>]
    function+all {
    db0
    while(*) {
    e-
    }
    while(*) {
    ~0
    e+
    }
    }

## Change session

These functions go to the first or last session or to the next or previous session whose file name matches a pattern.

    # Go to first session.
    # usage: <efirst
    function+efirst {
    db0
    while(*) {
    e-
    }
    f
    }

    # Go to last session.
    # usage: <elast
    function+elast {
    db0
    while(*) {
    e+
    }
    f
    }

    # Go to next matching session.
    # usage: <enext <pattern>
    function+enext {
    db0
    H-
    ebvar+
    while(*) {
    e+
    ![ -n "${EB_BASE%%*~0*}" ]
    }
    f
    }

    # Go to previous matching session.
    # usage: <eprev <pattern>
    function+eprev {
    db0
    H-
    ebvar+
    while(*) {
    e-
    ![ -n "${EB_BASE%%*~0*}" ]
    }
    f
    }

## List sessions

This function lists the sessions whose file name matches a pattern.

    # List matching sessions.
    # usage: <elist [<pattern>]
    function+elist {
    db0
    while(*) {
    e-
    }
    H-
    ebvar+
    while(*) {
    ![ -z ${EB_BASE%%*~0*} ]
    if(*) {
    f
    }
    e+
    }
    }

## Search sessions for a regular expression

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

## Unstack buffers

As you open new buffers in a session, you build a stack of buffers. This function moves each buffer in the stack to its own session.

    # Unstack buffers.
    # usage: <unstack
    function+unstack {
    db0
    while(*) {
    M0
    }
    }

## Quit sessions

This simple function quits sessions until it reaches a session that contains a buffer with unwritten changes.
When a buffer has unwritten changes, you can use the `w` command to write the changes to a file.
Use the function again to quit the current session and continue quitting sessions.

    # Quit sessions
    # usage: <q
    function+q {
    db0
    while(*) {
    q
    }
    f
    bw
    }