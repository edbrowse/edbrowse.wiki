# Accessing facebook.com

Like most social media sites, facebook is very graphical, and very difficult to use from edbrowse,
or with any screen reader.
However, facebook has a mobile friendly website, `m.facebook.com`.
This is perfect!
You don't even need javascript - so turn it off  with nojs = facebook.com.
You can create an account (no captcha),
then enjoy most of facebook's features.
First, a cleanup function that removes most of the commercials.
I look for a commercial header, then enter a loop deleting that type of commercial, as long as I can.
There can be two of the same kind of commercial on a page.
The dot is there just in case you want to see what is being deleted along the way.
The Suggested Pages is a bit dodgy, since there is no clear end marker for the commercial.
I just assume there are three suggested pages, and stop at the third instance of {Like}.
You can always refresh the page if you want to see how it was.

I start at the first h3, the first article.
Type / to move to the next article, and so on.
You may want to search without wrap, sw-, so the end of the page is the end, then <fbn takes you to the next page.

    function:fbclean {
        /Suggested Post/X
        while(*) {
            .
            .,/Frame {xti}/d
            if(*) {
            /Suggested Post/X
            } else {
            /x@x@x@/X
            }
        }
        /Suggested Group/X
        while(*) {
            .
            .,/{See More}/d
            if(*) {
            /Suggested Group/X
            } else {
            /x@x@x@/X
            }
        }
        /likes* {[\w ]+}\.*$/X
        while(*) {
            .
            .,/Frame {xti}/d
            if(*) {
            /likes* {[\w ]+}\.*$/X
            } else {
            /x@x@x@/X
            }
        }
        /^Suggested Pages$/X
        if(*) {
            ks
            /^{Like}$/X
            if(*) {
            /^{Like}$/X
            /^{Like}$/X
            's,.d
            }
        }
        g/{No automatic alt text available}/d
        1X
        /h3/
    }

The cleanup function is called by fbs (facebook start), and fbn (facebook next).

    function:fbs {
        b m.facebook.com
        <fbclean
    }

    function:fbn {
        /See More Stories/g
        <fbclean
    }

fbs assumes your cookies will log you in and take you straight to your home page.
If not, the clean function probably won't do any harm, and will just start printing the login page.
Log in, and then the cookies should make it all work next time around.
