This function changes a file name using a substitution string.

When the file name is `toys`, the command `<fs /y/ol/` changes the file name to `tools`.
When the file name is `2023-03-23`, the command `<fs /3/4/g` changes the file name to `2024-04-24`.

    # Change file name using substitution.
    # usage: <fs <substitution>
    function+fs {
    db0
    H-
    sw+
    e/temporary buffer for function fs to use
    if(*) {
    eret
    ebvar-
    !echo temporary buffer already exists
    } else {
    ebvar+
    !true
    ebvar-
    bw
    enew
    f temporary buffer for function fs to use
    M0
    e/temporary buffer for function fs to use
    r !echo '_
    s~0
    if(*) {
    -X
    if(*) {
    ,.d
    }
    s/^/f /
    bw
    eret
    <+/temporary buffer for function fs to use
    } else {
    h
    bw
    eret
    }
    q/temporary buffer for function fs to use
    }
    }