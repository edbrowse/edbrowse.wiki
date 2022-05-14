This function combines a series of WordPress blog posts into a single buffer. You start the function on a blog post. The function stops when it cannot find a link to the next blog post.

    # Combine Wordpress blog posts
    # usage: <wpblog
    # This function uses session 999.
    function:wpblog {
    db0
    H-
    sw+
    js-
    ub
    if(?) {
    }
    e999
    eret
    while(*) {
    ,s/\(>\)\(\t<\/header>.*\)/$1\n$2/gf
    /<header class="entry-header">/f+X
    .,/<\/header>/f-w999@$
    /<div class="entry-content">/f+X
    .,/<div id="atatags-/f-w999@$
    if(?) {
    .,/<div id="jp-post-flair"/f-w999@$
    }
    /<div id="comments"/f+X
    if(*) {
    .,/<div id="respond" class="comment-respond">/f-w999@$
    }
    ,s/\(.\)\(<a \)/$1\n$2/gf
    /<a .*rel="next">/f g-
    }
    e999
    # Some WordPress blogs use this id, so we remove them all to avoid having the id more than once.
    ,s/<h2 id="comments-title">/<h2>/gf
    bw
    eret
    enew
    r999
    q999
    bw
    }
    