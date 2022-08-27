This simple function uses `sort` to sort the lines in the buffer. You can use the `^` command to return to the buffer or the `M` command to move the buffer containing the sorted lines to a new session.

    # Sort lines.
    # usage: <sort [options]
    # This function uses ~/temporary_file_$PPID.txt.
    function:sort {
    db0
    w !umask 0177 && sort ~0 > ~/temporary_file_$PPID.txt
    bw
    enew
    r !cat ~/temporary_file_$PPID.txt
    !rm ~/temporary_file_$PPID.txt
    bw
    1
    if(?) {
    ^
    }
    }
