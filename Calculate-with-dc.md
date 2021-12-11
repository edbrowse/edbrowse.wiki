## Send a command to `dc`

If the current line contains a number, the `dc` function sends the line and the command to `dc`, replacing the current line with the output from `dc`.
If the current line does not contain a number, the `dc` function sends the command to `dc`, appending the output from `dc` after the current line.
In both cases, the output is the stack from `dc`.

Suppose that the current line is:

    1 2 3 4

The command `<dc +*+` changes the line to:

    15

    # Send a command to dc
    # usage: <dc [commands]
    # If the current line contains a number, this function sends the current line before the command.
    function:dc {
    db0
    # Check whether the current line contains a number.
    s/\d/&/
    if(*) {
    # Prepare negative numbers for dc.
    s/^-\(\d+\(\.\d*\)?\)/_$1/
    s/\(\s+\)-\(\d+\(\.\d*\)?\)/$1_$2/g
    r !dc -e "'. ~0 f" | sed ':z;$!N;s/\(.*\)\n\(.*\)/\2 \1/;tz'
    -d
    } else {
    r !dc -e "~0 f" | sed ':z;$!N;s/\(.*\)\n\(.*\)/\2 \1/;tz'
    }
    db1
    }

## Send each number on a line to `dc` separately

If the current line contains 1 or more numbers, the `ldc` function sends each number and the same command to `dc` separately, replacing the number with the output from `dc`.
If the current line does not contain a number, the `ldc` function sends the command to `dc`, appending the output from `dc` after the current line.
In all cases, the output is the stack from `dc`.

Suppose that the current line is:

    1 2 3 4

The command `<ldc 1 + 2 ^` changes the line to:

    4 9 16 25

    # Send each number on a line separately to dc
    # usage: <ldc [commands]
    # This function uses the labels y and z to keep track of the current line.
    function+ldc {
    db0
    # Check whether the current line contains a number.
    s/\d/&/
    if(*) {
    -ky
    if(*) {
    s/-?\d+\(\.\d*\)?/\n&\n/g
    kz
    'y+,'zg/^-?\d+\(\.\d*\)?$/<dc ~0
    'y+,'zj
    } else {
    s/-?\d+\(\.\d*\)?/\n&\n/g
    kz
    1,'zg/^-?\d+\(\.\d*\)?$/<dc ~0
    1,'zj
    }
    } else {
    r !dc -e "~0 f" | sed ':z;$!N;s/\(.*\)\n\(.*\)/\2 \1/;tz'
    }
    p
    db1
    }