These functions can help when working with multiple sessions.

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