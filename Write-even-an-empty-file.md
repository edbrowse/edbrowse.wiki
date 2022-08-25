As a safety feature, edbrowse does not let you write an empty file with the `w` command. You can use this simple function to write even an empty file.

    # Write even an empty file.
    # usage: <w {<file name>]
    function+w {
    w !if [ -z "~0" ]; then cat > "$EB_BASE"; else cat > "~0"; fi
    bw
    }