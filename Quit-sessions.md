This simple function quits sessions until it reaches a session that contains a buffer with unwritten changes. When a buffer has unwritten changes, you can use the `bw` command to tell Edbrowse to assume that it has written the changes or you can use the `w` command to write the changes to a file. After using either of these commands, start the function again to quit more sessions.

    # Quit sessions
    # usage: <q
    function+q {
    db0
    while(*) {
    q
    }
    f
    }