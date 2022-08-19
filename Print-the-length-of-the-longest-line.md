You can use this simple function to print the length of the longest line in the buffer. The function uses `awk`. Not all `awk` implementations handle multibyte characters and so give a length in bytes rather than characters. `gawk` can handle multibyte characters.

    # Print the length of the longest line.
    # usage: <ll [options]
    # With option -c, print the number of longest lines.
    # With option -l, print the longest lines.
    # With option -n, print the line numbers of the longest lines.
    function+ll {
    db0
    w !awk 'BEGIN { for (i = 1; (i < ARGC) && (no_more_options == 0); i++) { if (ARGV[i] ~ /^-[cln]*$/) { if (ARGV[i] ~ /c/) { print_line_count = 1 } if (ARGV[i] ~ /l/) { print_line = 1 } if (ARGV[i] ~ /n/) { print_line_number = 1 } ARGV[i] = "" } else if (ARGV[i] ~ /^--$/) { no_more_options = 1; ARGV[i] = "" } else { no_more_options = 1 } } longest_line_length = 0; if (print_line_count == 1) { line_count = 0 } if (print_line_number == 1) { line_number = 0 } } { line_length = length($0); if (line_length > longest_line_length || NR == 1) { longest_line_length = line_length; if (print_line_count == 1) { line_count = 1 } if (print_line_number == 1) { if (print_line == 1) { output = NR ": " $0 } else { output = NR } } else if (print_line == 1) { output = $0 } } else if (line_length == longest_line_length) { line_count++; if (print_line_number == 1) { if (print_line == 1) { output = output "\n" NR ": " $0 } else { output = output " " NR } } else if (print_line == 1) { output = output "\n" $0 } } } END { if (print_line_count == 1) { print longest_line_length ": " line_count } else { print longest_line_length } if (output != "") { print output } }' ~0
    }
