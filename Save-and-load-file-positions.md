You can use these functions to save and load your position in files.
This can make it easier to return to where you were in a file after taking a break.

Before quitting, the `sfp` function saves commands to a file to open the current files, return to the current line numbers, and set the current labels.

The `lfp` function runs the commands that you saved with the `sfp` function.

The `rf` function refreshes the buffer, restores the labels, and returns to the line number that you were on.

    # Write the line number of a label of the previous buffer on the stack.
    # usage: <getlabel <label>
    # Functions rf and sfp use this function.
    function+getlabel {
    up
    '~0X
    if(*) {
    var line=$(:EB_LN)
    down
    a:$(line)k~0
    var line=clear
    } else {
    down
    }
    }

    # Save commands to restore the file positions.
    # usage: <sfp [<partial file name>]
    function+sfp {
    db0
    while(*) {
    e-
    }
    while(*) {
    enew
    ^
    e+
    }
    while(*) {
    e-
    }
    var session=$(:EB_SESSION)
    while(*) {
    [ $(:EB_BASE) = ]
    if(?) {
    [ $(:EB_BASE) = $(:EB_FILE) ]
    if(*) {
    var command=e
    } else {
    var command=b
    }
    var file=$(:EB_BASE)
    var line=$(:EB_LN)
    etmp
    a:$(command) $(file)
    a:$(line)X
    <getlabel a
    <getlabel b
    <getlabel c
    <getlabel d
    <getlabel e
    <getlabel f
    <getlabel g
    <getlabel h
    <getlabel i
    <getlabel j
    <getlabel k
    <getlabel l
    <getlabel m
    <getlabel n
    <getlabel o
    <getlabel p
    <getlabel q
    <getlabel r
    <getlabel s
    <getlabel t
    <getlabel u
    <getlabel v
    <getlabel w
    <getlabel x
    <getlabel y
    <getlabel z
    a:M0
    [ $(session) != $(:EB_SESSION) ]
    if(*) {
    w$(session)@$
    }
    }
    e+
    }
    [ $(session) != $(:EB_SESSION) ]
    if(*) {
    e$(session)
    }
    w ~/data/other/file_positions_~0.txt
    while(*) {
    q
    }
    }

    # Load file positions.
    # usage: <lfp [<partial file name>]
    function+lfp {
    db0
    e ~/data/other/file_positions_~0.txt
    etmp
    <+1
    ^^
    .X
    if(?) {
    up
    if(*) {
    down
    } else {
    q
    }
    }
    }

    # Refresh the file and return to the current line number.
    # usage: <rf
    function+rf {
    db0
    var line=$(:EB_LN)
    enew
    a:$(line)X
    <getlabel a
    <getlabel b
    <getlabel c
    <getlabel d
    <getlabel e
    <getlabel f
    <getlabel g
    <getlabel h
    <getlabel i
    <getlabel j
    <getlabel k
    <getlabel l
    <getlabel m
    <getlabel n
    <getlabel o
    <getlabel p
    <getlabel q
    <getlabel r
    <getlabel s
    <getlabel t
    <getlabel u
    <getlabel v
    <getlabel w
    <getlabel x
    <getlabel y
    <getlabel z
    var line=clear
    bw
    up
    rf
    <*-1
    down
    ^
    }
