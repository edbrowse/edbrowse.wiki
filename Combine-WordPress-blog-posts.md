This function combines a series of WordPress blog posts into a single buffer.
Start the function on a blog post.
The function stops when it cannot find a link to the next blog post.

    # Combine WordPress blog posts.
    # usage: <wpblog
    function:wpblog {
    db0
    etmp
    M0
    eret
    var session=$(:EB_SESSION)
    eret
    ub
    if(?) {
    }
    H-
    sw+
    js-
    while(*) {
    ,s/\(>\)\(\t<\/header>.*\)/$1\n$2/gf
    /<h[12] class="entry-title">/fw$(session)@$
    /<div class="entry-content">/f+X
    .,/<div id="atatags-/f-w$(session)@$
    if(?) {
    .,/<div id="jp-post-flair"/f-w$(session)@$
    }
    /<div id="comments"/f+X
    if(*) {
    .,/<div id="respond" class="comment-respond">/f-w$(session)@$
    }
    ,s/\(.\)\(<a \)/$1\n$2/gf
    /<a .*rel="next">/fX
    if(*) {
    nostack g-
    } else {
    [ 0 = 1 ]
    }
    }
    eret
    g/^\t*$/fd
    g/<h2[^>]*>$/fj
    # Some WordPress blogs use this id, so we remove each such id to avoid having the id more than once.
    ,s/<h2 id="comments-title">/<h2>/gf
    eret
    etmp
    r$(session)
    q$(session)
    var session=clear
    }