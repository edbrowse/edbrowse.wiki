This function lists all the words in the current buffer that do not appear in an external word list. If there are no such words, the function returns to the buffer. You can use the `^` command to return to the buffer (losing the list) or the `M` command to return to the buffer and move the word list to another session. The function uses the external word list `/usr/share/dict/words` by default. You can use multiple word lists. You can create your own word lists.

Suppose that the buffer includes the words "word", "Word", and "WORD". Suppose that the external word list contains "word" but not "Word" or "WORD". When you do not pass the function an argument, the function does not list "Word" or "WORD". When you pass the function an argument that is 1 character long, the function lists "WORD" but not "Word". When you pass the function an argument that is more than 1 character long, the function lists "Word" and "WORD".

    # List the words that are not in a word list.
    # usage: <spell [option]
    # When there is no argument and "word" is in the external list, do not list "Word" or "WORD".
    # When the argument is 1 character long and "word" is in the external list, do not list "Word".
    # When the argument is more than 1 character long, treat "word", "Word", and "WORD" as different words.
    # This function uses session 999 and ~/temporary_file.txt.
    function:spell {
    db0
    # List the words in the buffer.
    w999
    e999
    ,s/ +/\n/gf
    ,s/^[^[:alpha:]]+//gf
    v/^https?:\/\//fs/[^[:alpha:]]+$//gf
    g/^$/fd
    # Check the external word list for each word.
    # To use a different external word list, edit the next line.
    w !awk '{ word_list[$0]++ } END { while ((getline input < "/dev/stdin") > 0) { if (0 == (input in word_list)) { word_list[input]; if ((length("~0") < 2) && (input ~ /^[[:upper:]][[:lower:]]*$/)) { if (0 == (tolower(input) in word_list)) { print input } } else if ((length("~0") == 0) && (input ~ /^[[:upper:]]*$/)) { if ((0 == (tolower(input) in word_list)) && (0 == ((substr(input, 1, 1) tolower(substr(input, 2))) in word_list))) { print input } } else { print input } } } }' /usr/share/dict/words > ~/temporary_file.txt
    bw
    eret
    q999
    bw
    enew
    r ~/temporary_file.txt
    !rm ~/temporary_file.txt
    bw
    # Delete the next line if you do not want this feedback.
    =
    1
    if(?) {
    ^
    }
    }
    