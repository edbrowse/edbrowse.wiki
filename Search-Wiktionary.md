This function makes it easier to search Wiktionary.

    #Search wiktionary.
    #usage: <wt [search terms]
    function+wt {
    db0
    b en.wiktionary.org/wiki/~0
    sw+
    /h2 Contents/+2
    if(?) {
    #Use X at the end of the next line if you want to suppress this output.
    /does not yet have an entry for/
    if(?) {
    /^h2 /
    }
    }
    db1
    }