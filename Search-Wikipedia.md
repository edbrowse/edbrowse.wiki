# Searching Wikipedia

This function makes it easier to search Wikipedia. If the search terms match a page title, that page opens. If the search terms do not match a page title, the funcion moves to the first search result and stops. To move to the next search result, you can use the `/` command.

    #Search wikipedia.
    #usage: <wp [article name or search terms]
    function+wp {
    db0
    b https://en.wikipedia.org/wiki/~0
    #Use X at the end of the next line if you want to suppress this output.
    /does not have an article with this exact name/
    if(*) {
    /Search/ g
    #Use X at the end of the next line if you want to suppress this output.
    /results/
    /already covered/X
    if(*) {
    /* {/
    } else {
    /results/
    }
    } else {
    #Use X at the end of the next line if you want to suppress this output.
    /h1/
    /Wikipedia/X
    /^[^{}]*[^}.]$/
    }
    db1
    }