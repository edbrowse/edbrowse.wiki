# Accessing facebook.com

Like most social media sites, facebook is very graphical, and very difficult to use from edbrowse,
or with any screen reader.
However, facebook has a mobile friendly website, `m.facebook.com`.
This is perfect!
You can create an account (no captcha),
then enjoy most of facebook's features.
First, a cleanup function that removes most of the commercials.
Haven't figured out how to get rid of the "Suggested Pages" yet, as there is no clear end marker for that one.

    function:fbclean {
        /Suggested Post/X
        while(*) {
            .,/Frame {xti}/d
            /Suggested Post/X
        }
        /Suggested Group/X
        while(*) {
            .,/{See More}/d
            /Suggested Group/X
        }
        /likes* {[\w ]+}\.*$/X
        while(*) {
            .,/Frame {xti}/d
            /likes* {[\w ]+}\.*$/X
        }
        14X
        z50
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
