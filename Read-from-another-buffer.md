This simple function reads lines from another buffer.

    #Read from another buffer.
    #usage <r <buffer number> <address range>
    function+r {
    db0
    e~1
    ~2w999
    eret
    r999
    q999
    db1
    }