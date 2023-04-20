These functions can help when working with multiple sessions or with multiple buffers.
As you open new buffers in a session, you build a stack of buffers.
Each session has its own stack of buffers.

## Edit multiple sessions in the same way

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
    ft
    if(?) {
    f
    }
    }

    # Go to last session.
    # usage: <elast
    function+elast {
    db0
    while(*) {
    e+
    }
    ft
    if(?) {
    f
    }
    }

    # Go to next matching session.
    # usage: <enext <pattern>
    function+enext {
    db0
    H-
    ebvar+
    while(*) {
    e+
    ![ -z $EB_BASE ] || [ -n "${EB_BASE%%*~0*}" ]
    }
    ft
    if(?) {
    f
    }
    }

    # Go to previous matching session.
    # usage: <eprev <pattern>
    function+eprev {
    db0
    H-
    ebvar+
    while(*) {
    e-
    ![ -z $EB_BASE ] || [ -n "${EB_BASE%%*~0*}" ]
    }
    ft
    if(?) {
    f
    }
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
    ![ -n "$EB_BASE" ] && [ -z ${EB_BASE%%*~0*} ]
    if(*) {
    ft
    if(?) {
    f
    }
    }
    e+
    }
    }

## Search sessions for a regular expression

These functions search for a regular expression in the buffer in the current session (without wrapping) and search the buffer in the next or previous session when they fail to find a match in the buffer in the current session.
The functions `next` and `nexti` search forward.
The functions `prev` and `previ` search backward.
The functions `next` and `prev` are case sensitive.
The functions `nexti` and `previ` are case insensitive.

    # Find the next match across sessions.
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
    if(*) {
    }
    e+
    sw+
    kz
    $X
    if(*) {
    }
    /~0/f
    }
    }

    # Find the previous match across sessions.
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
    if(*) {
    }
    e-
    sw+
    kz
    1X
    if(*) {
    }
    ?~0?f
    }
    }

    # Find the next match case insensitively across sessions.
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
    if(*) {
    }
    e+
    sw+
    kz
    $X
    if(*) {
    }
    /~0/if
    }
    }

    # Find the previous match case insensitively across sessions.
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
    if(*) {
    }
    e-
    sw+
    kz
    1X
    if(*) {
    }
    ?~0?if
    }
    }

## Quit sessions

This function quits sessions until it reaches a session that contains a buffer with unwritten changes.
When a buffer has unwritten changes, you can use the `w` command to write the changes to a file.
Use the function again to quit the current session and continue quitting sessions.

    # Quit sessions.
    # usage: <q
    function+q {
    db0
    while(*) {
    q
    }
    ft
    if(?) {
    f
    }
    bw
    }

## Change buffer

These functions go to the top or bottom buffer or down or up to the buffer whose file name matches a pattern.

    # Go to top buffer.
    # usage: <btop
    function+btop {
    db0
    while(*) {
    up
    }
    ft
    if(?) {
    f
    }
    }

    # Go to bottom buffer.
    # usage: <bbot
    function+bbot {
    db0
    while(*) {
    down
    }
    ft
    if(?) {
    f
    }
    }

    # Go down to matching buffer.
    # usage: <bfdown <pattern>
    function+bfdown {
    db0
    H-
    ebvar+
    while(*) {
    down
    ![ -z $EB_BASE ] || [ -n "${EB_BASE%%*~0*}" ]
    }
    ft
    if(?) {
    f
    }
    }

    # Go up to matching buffer.
    # usage: <bfup <pattern>
    function+bfup {
    db0
    H-
    ebvar+
    while(*) {
    up
    ![ -z $EB_BASE ] || [ -n "${EB_BASE%%*~0*}" ]
    }
    ft
    if(?) {
    f
    }
    }

## List buffers

This function lists the buffers whose file name matches a pattern.

    # List matching buffers.
    # usage: <bflist [<pattern>]
    function+bflist {
    db0
    while(*) {
    up
    }
    H-
    ebvar+
    while(*) {
    ![ -n "$EB_BASE" ] && [ -z ${EB_BASE%%*~0*} ]
    if(*) {
    ft
    if(?) {
    f
    }
    }
    down
    }
    }

## Search buffers for a regular expression

These functions search for a regular expression in the current buffer (without wrapping) and search the buffers in the current session when they fail to find a match in the current buffer.
The functions `bcdown` and `bcdowni` search down.
The functions `bcup` and `bcupi` search up.
The functions `bcdown` and `bcup` are case sensitive.
The functions `bcdowni` and `bcupi` are case insensitive.

    # Find the next match across buffers.
    # usage: <bcdown <regular expression>
    # This function uses the label z.
    function+bcdown {
    db0
    H-
    sg+
    sw-
    kz
    /~0/f
    while(?) {
    'zX
    if(*) {
    }
    down
    sw+
    kz
    $X
    if(*) {
    }
    /~0/f
    }
    }

    # Find the previous match across buffers.
    # usage: <bcup <regular expression>
    # This function uses the label z.
    function+bcup {
    db0
    H-
    sg+
    sw-
    kz
    ?~0?f
    while(?) {
    'zX
    if(*) {
    }
    up
    sw+
    kz
    1X
    if(*) {
    }
    ?~0?f
    }
    }

    # Find the next match case insensitively across buffers.
    # usage: <bcdowni <regular expression>
    # This function uses the label z.
    function+bcdowni {
    db0
    H-
    sg+
    sw-
    kz
    /~0/if
    while(?) {
    'zX
    if(*) {
    }
    down
    sw+
    kz
    $X
    if(*) {
    }
    /~0/if
    }
    }

    # Find the previous match case insensitively across buffers.
    # usage: <bcupi <regular expression>
    # This function uses the label z.
    function+bcupi {
    db0
    H-
    sg+
    sw-
    kz
    ?~0?if
    while(?) {
    'zX
    if(*) {
    }
    up
    sw+
    kz
    1X
    if(*) {
    }
    ?~0?if
    }
    }

## Unstack buffers

This function moves each buffer in the stack in the current session to its own session.

    # Unstack buffers.
    # usage: <unstack
    function+unstack {
    db0
    while(*) {
    M0
    }
    }