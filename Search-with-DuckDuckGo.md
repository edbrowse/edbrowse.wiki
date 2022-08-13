These functions make it easier to search with DuckDuckGo. The functions move to the first search result and stop. To move to the next search result, you can use the `/` command.

    # Search using DuckDuckGo.
    # usage: <ddg <search terms>
    function:ddg {
    db0
    H-
    js-
    b https://www.duckduckgo.com/
    sw+
    /<>/f i1=~0
    i2*
    /^h2 /
    }

    # Search for the contents of the current line using DuckDuckGo.
    # usage: <lddg [<extra keywords>]
    # This function uses session 999.
    function:lddg {
    db0
    H-
    .w999
    b https://www.duckduckgo.com/
    sw+
    /<>/f i1<999
    i1/$/ ~0/f
    q999
    i2*
    /^h2 /
    }
