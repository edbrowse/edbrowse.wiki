This simple function compares the current buffer with the saved file.
The function puts the result in a new buffer in the current session.
Use the `^` or `up` commands to return to the buffer.

    # Compare the buffer with the saved file.
    # usage: <diff
    function+diff {
    db0
    lsX
    if(*) {
    p directory mode
    } else {
    var file:=$(:EB_BASE)
    etmp
    r+1
    W !diff "$file" -; true
    f diff $(:file) -
    var file:=clear
    =
    1
    if(?) {
    up
    }
    }
    }