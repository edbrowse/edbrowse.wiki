This simple function compares the current buffer with the saved file.

    # Compare the current buffer with the saved file.
    # usage: <diff
    function+diff {
    db0
    H-
    ebvar+
    w !diff -s - "$EB_FILE" | more
    }