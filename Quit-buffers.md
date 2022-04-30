This simple function quits buffers until it reaches a buffer that has unwritten changes. In a buffer with unwritten changes, you can use the `bw` command to tell Edbrowse to assume that it has written the changes or you can use the `w` command to write the changes to a file. After using either of these commands, start the function again to quit more buffers.

    # Quit sessions
    # usage: <q
    function+q {
    while(*) {
    q
    }
    }
