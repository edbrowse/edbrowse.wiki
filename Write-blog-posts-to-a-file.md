This function writes a series of blog posts to a file. You can start the function on a blog post and the function tries to navigate to the next post. The function appends the main part of the blog post and any comments to a file. The function relies on a specific heading structure and the presence of a "Post navigation" heading with a "Next" link to the next post. Many WordPress blogs have these features, but not all. Perhaps you can change the function to work with the blog posts that you want to write to a file.

    # Save Wordpress blog posts to a file
    # usage: <wpblog <file>
    function+wpblog {
    db0
    H-
    sw+
    $X
    while(*) {
    !echo $EB_BASE >> ~0
    /^h1[^{]*$/fX
    .,/^h\d /f-w+ ~0
    /^h2 \(\d+ thoughts? on \|One thought on \)/fX
    if(*) {
    .,/^h\d /f-w+ ~0
    }
    /^h\d Post navigation$/fX
    /{Next/fX
    A
    b
    /{Next/fX
    nostack g
    }
    }