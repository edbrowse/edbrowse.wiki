These functions can help you search for text.

The `pw` function prints a word on the current line and makes it the remembered search string so that you can search for it without typing it.
The function argument is the number of the word on the line.

The `sl` function makes the current line the remembered search string so that you can search for the whole line without typing it.

    # Print a word on the current line and make it the remembered search string.
    # usage: <pw [number of word on line]
    function+pw {
    db0
    H-
    etmp
    r+1@.
    s/\w+/\n&\n/f~0
    if(*) {
    d
    1d
    p
    s/.*/.g\/&\/X/f
    up
    <-1
    } else {
    h
    up
    }
    }

    # Make the current line the remembered search string.
    # usage: <sl
    function+sl {
    db0
    etmp
    r+1@.
    s/[$*+./?\\^{|}[]/\\&/fg
    if(*) {
    }
    s/.*/.g\/^&$\/X/f
    up
    <-1
    }