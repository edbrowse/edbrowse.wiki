# Accessing twitter.com

Like most social media sites, twitter is very graphical, and very difficult to use from edbrowse,
or with any screen reader.
However, twitter has a mobile friendly website, `mobile.twitter.com`.
This is perfect!
You don't even need javascript - so turn it off  with
nojs = twitter.com.
You can create an account (no captcha),
then enjoy most of twitter's features.
The following function logs me in quickly.

    #  twitter log in
    function+twit {
        b https://mobile.twitter.com/
#  If the cookies remember you then there is no login screen
/email or username/+X
if(*) {
i=eklhad64
/</ i=password
/</ i*
}
5
    }

Use this function if you want to automatically skip past Twitter commercials.

    #  twitter log in
    function+twit {
        b https://mobile.twitter.com
#  If the cookies remember you then there is no login screen
/email or username/+X
if(*) {
i=eklhad64
/</ i=password
/</ i*
}
        /{Dismiss}$/X
        while(*) {
            p
            g$
            /{Dismiss}$/X
        }
5
    }

Other twitter clients exist, but they don't dovetail nicely with edbrowse,
and are beyond the scope of this article.

