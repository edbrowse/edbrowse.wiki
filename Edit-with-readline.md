You can use this simple function to edit the text of the current line with `readline`.

    # Edit the current line with readline.
    # usage: <el
    function+el {
    db0
    r !bash -c 'IFS=""; read -er -i "$EB_DOT" line; echo $line'
    -X
    if(*) {
    d
    }
    }