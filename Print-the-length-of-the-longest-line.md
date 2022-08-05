You can use this simple function to print the length of the longest line in the buffer. The function uses `awk`. Not all `awk` implementations handle multibyte characters and so give a length in bytes rather than characters. `gawk` can handle multibyte characters.

    # Print the maximum line length.
    # usage: <maxll
    function+maxll {
    db0
    w !awk '{ line_length = length($0); if (line_length > maximum_line_length) { maximum_line_length = line_length } } END { print maximum_line_length }'
    }