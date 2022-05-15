This function makes it easier to search Wikipedia. If the search terms match a page title case insensitively, that page opens. Otherwise, the function moves to the first search result. To move to the next search result, you can use the `/` command.

    # Search Wikipedia.
    # usage: <wp <article name or search terms>
    function+wp {
    db0
    H-
    js-
    b https://en.wikipedia.org/wiki/~0
    sw+
    /does not have an article with this exact name/fX
    if(*) {
    /Search/fg
    /results/fX
    /already covered/fX
    if(*) {
    /^* {~0}/iX
    if(*) {
    g
    # Use X at the end of the next line if you want to suppress this output.
    /h1/f
    /^{Jump to navigation}/fX
    /./f
    } else {
    /* {/
    }
    } else {
    /results/f
    }
    } else {
    # Use X at the end of the next line if you want to suppress this output.
    /h1/f
    /^{Jump to navigation}/fX
    /./f
    }
    }
    