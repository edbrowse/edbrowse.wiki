This simple function writes the lines in an address range to another buffer.

    #Write to another buffer.
    #usage <w <source address range> <destination buffer number> <destination address>
    function+w {
    db0
    ~1w999
    e~2
    ~3r999
    eret
    q999
    db1
    }