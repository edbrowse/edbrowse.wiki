You can edit this function so that it can sign you into this GitHub wiki.
If the GitHub system sends you a device verification code, this function checks your IMAP mail account, reads the verification code, and enters the verification code in the form.

    # Sign into the edbrowse wiki on GitHub.
    # usage: <ghwiki
    # This function uses session 999.
    function+ghwiki {
    db0
    H-
    sw+
    js-
    b https://github.com/CMB/edbrowse/wiki
    /{Sign in}/g
    if(*) {
    # Replace me@example.com with the email address that you use for GitHub.
    /Username/ i=me@example.com
    # Replace my_password with your GitHub password.
    # or, to enter your password each time, replace i=my_password with ipass
    /Password/ i=my_password
    i2*
    /^Device Verification Code <>/X
    if(*) {
    e999
    ebvar-
    # The -f1 uses the first mail account in the configuration file.
    # The 1 is for the IMAP folder where new messages arrive.
    r !while true; do temp=$(printf "%s\n" "l 1" 1 "/[GitHub] Please verify your device" g q | edbrowse -f1) && temp=${temp##*Verification code: } && temp=${temp%%[!0-9][!0-9]If you did not attempt*}; if [ ${#temp} -eq 6 ]; then break; else sleep 5; fi; done; echo $temp
    bw
    eret
    i<999@.
    q999
    i*
    }
    #/^h1 /X
    #/^h1 /X
    #/^h1 /
    }
    /^h1 /X
    /^h1 Home/X
    /^h1 /
    }