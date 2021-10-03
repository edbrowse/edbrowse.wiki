This simple function writes the current line to another buffer.

    #Write the current line to another buffer.
    #usage: <w <buffer number>
    function+w {
    db0
    .w999
    e~1
    r999
    eret
    q999
    db1
    }