You can use the `a` command to keep appending lines until you type a line consisting of just a period ("."). Sometimes you just want to append a single line. You can use this function to append the text that you type after the function name. The function keeps appending text until you type a line that does not end with a backslash ("\").

    # Append text after the current line.
    # usage: <a <text>
    # End the line of text with a backslash ("\") to append another line.
    function+a {
    a
    ~0
    .
    s/\\$//
    while(*) {
    r !IFS=""; read -r line; echo "$line"
    s/\\$//
    }
    }