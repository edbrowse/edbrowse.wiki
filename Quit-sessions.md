This simple function quits sessions until it reaches a session that contains a buffer with unwritten changes. When a buffer has unwritten changes, you can use the `w` command to write the changes to a file. Start the function again to quit the current session and continue quitting sessions.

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