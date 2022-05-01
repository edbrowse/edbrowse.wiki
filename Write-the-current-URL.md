This simple function writes the URL (or file name) of the current buffer (or the URLs of the links on the current line) to another buffer or to a file. When writing to a buffer in another session, the function writes the URL after the current line. When writing to a file, the function adds the URL to the end of the file.

    # Write the current URL
    # usage <u [session or file]
    function:u {
    db0
    A
    if(?) {
    h
    } else {
    # Remove surrounding HTML code.
    v/^<br><a href='/fd
    ,s/^<br><a href='//f
    ,s/'>$//f
    # Replace character entity references.
    g/^[a-z]+:\/\//fs/&amp;/\&/gf
    g/^[a-z]+:\/\//fs/&apos;/'/gf
    # Percent encode some reserved characters.
    g/^[a-z]+:\/\//fs/!/%21/gf
    g/^[a-z]+:\/\//fs/\$/%24/gf
    g/^[a-z]+:\/\//fs/;/%3B/gf
    bw
    e~1
    if(*) {
    eret
    w~1@.
    } else {
    w+ ~0
    }
    ^
    }
    }