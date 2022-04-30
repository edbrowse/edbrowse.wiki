This function makes it easier to search Wiktionary.

    # Search wiktionary.
    # usage: <wt <search terms>
    function+wt {
    db0
    H-
    js-
    b en.wiktionary.org/wiki/~0
    sw+
    /h2 Contents/f+2
    if(?) {
    # Use X at the end of the next line if you want to suppress this output.
    /does not yet have an entry for/f
    if(?) {
    /^h2 /
    }
    }
    }