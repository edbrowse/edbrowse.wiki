This function changes a file name using the substitution string that you give it.

Examples:

* When the file name is `toys`, the command `<fs /y/ol/` changes the file name to `tools`.
* When the file name is `2023-03-23`, the command `<fs /3/4/g` changes the file name to `2024-04-24`.

    # Change file name using substitution.
    # usage: <fs <substitution>
    # This function uses session 999.
    function+fs {
    db0
    H-
    ebvar+
    !true
    ebvar-
    e999
    bw
    enew
    r !echo $EB_FILE
    s~0
    if(*) {
    -X
    if(*) {
    ,.d
    }
    s/^/f /
    bw
    eret
    <+999
    } else {
    h
    }
    q999
    }