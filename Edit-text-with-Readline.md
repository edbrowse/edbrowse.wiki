You can use this simple function to edit the text of the current line with Readline.

    # Edit the current line with Readline.
    # usage: <el
    function+el {
    db0
    r !bash -c 'IFS=""; read -er -i '. line; echo $line'
    -X
    if(*) {
    d
    }
    }