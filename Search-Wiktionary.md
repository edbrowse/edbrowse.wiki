This function makes it easier to search Wiktionary.

    # Search Wiktionary.
    # usage: <wt <search terms>
    function+wt {
    db0
    H-
    js-
    b en.wiktionary.org/wiki/~0
    sw+
    /^1\. /fX
    if(*) {
    ?^h\d ?f
    /^\(\d+\. \|h\d \)/
    } else {
    /^</ i3*
    /^-/fX
    /^* /
    }
    }
    