This simple function writes the URL (or file name) of the current buffer (or the URLs of the links on the current line) to a buffer or file. When writing to a buffer, the function writes the URL after the current line. When writing to a file, the function adds the URL to the end of the file.

    #Write the current URL to a buffer or file.
    #usage <url [buffer or file]
    function+url {
    db0
    A
    if(?) {
    h
    } else {
    v/href/d
    ,s/.*='//
    ,s/'.*//
    e~1
    if(*) {
    eret
    w999
    e~1
    r999
    q999
    eret
    } else {
    w+ ~0
    }
    bw
    ^
    }
    db1
    }