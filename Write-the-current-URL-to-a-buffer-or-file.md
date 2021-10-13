This simple function writes the URL (or file name) of the current buffer (or the URLs of the links on the current line) to a buffer or file. When writing to a buffer, the function writes the URL after the current line. When writing to a file, the function adds the URL to the end of the file.

    #Write the current URL to a buffer or file.
    #usage <url [buffer or file]
    function:url {
    db0
    A
    if(?) {
    h
    } else {
    #Remove surrounding HTML code.
    v/^<br><a href='/d
    ,s///
    ,s/'>$//
    #Replace a character entity reference.
    g/^[a-z]+:\/\//s/&amp;/\&/g
    #Percent encode some reserved characters.
    g/^[a-z]+:\/\//s/%\(?![0-9A-Fa-f]{2}\)//g
    g/^[a-z]+:\/\//s/!/%21/g
    g/^[a-z]+:\/\//s/\$/%24/g
    g/^[a-z]+:\/\//s/'/%27/g
    g/^[a-z]+:\/\//s/(/%28/g
    g/^[a-z]+:\/\//s/)/%29/g
    g/^[a-z]+:\/\//s/*/%2A/g
    g/^[a-z]+:\/\//s/;/%3B/g
    e~1
    if(*) {
    eret
    w~1@.
    } else {
    w+ ~0
    }
    bw
    ^
    }
    db1
    }