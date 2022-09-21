# Edbrowse as an IRC client.

Edbrowse can participate in irc chat sessions, on multiple servers in parallel.
An example is perhaps the best form of documentation.
Issue this command to join the edbrowse developers on irc.
(This is not guaranteed to be current; we switch servers from time to time.)

    irc 8 9 irc.libera.chat nickname #edbrowse

Use your nickname here; whatever nickname you want for your irc session.
If you have established a password, use nickname:password.
This is consistent with ftp and other protocols.

Use domain:port for a different port; default is 6667.

The group is optional.
If you don't specify a group on the irc line,
You will have to send :j group to the server.

Sessions 8 and 9 are created or commandeered for this irc chat.
Session 9 is readonly; although you can delete lines if you wish.
IRC comments are appended to this buffer as they arrive.
If you are at the end of buffer, just hit return to see if anything new has come in.
Switch to other sessions, do some work,
then go back to session 9 and hit return.
You may want an instance of edbrowse in its own console,
to run all your irc sessions.

Session 8 is for your input. Create some text, then type w to send.
The text will go away as it is sent to the server.
Switch to session 9 and you will see your comments,
and then any replies from your friends. Switch to session 8 to send more text. etc.

If you quit either session, the socket is closed,
and the other session is no longer in irc mode. It is simply text.
However, q is not allowed in session 8.
It is too easy to send some text and then quit by accident,
typing w and then q out of habit.

This capability uses sockets directly, and does not go through curl.
Thus cookies are not involved, nor proxies, nor ssl,
nor other features of curl.

Edbrowse recognizes some shorthand colon commands when sending to the server.

We already mentioned :j group, which joins a group.
The file names of sessions 8 and 9 will change when you join a group.

:l is a lock command, which I don't understand.
(This is open source software that I borrowed.)

:m nickname text, sends a private message to a person on your chat session.

:s group, switches to a different group.
It is possible to join multiple groups in the same irc session.

Functions can establish and monitor your irc sessions.
Here are some examples from my config file.

    function+ebirc {
    # set up edbrowse irc
    irc 8 9 irc.libera.chat eklhad #edbrowse
    e9
    }

    function:ebwho {
    # who is on edbrowse chat
    e8
    r !echo ":names #edbrowse"
    w
    e9
    }

    function+skirc {
    # set up skeakup irc
    irc 18 19 irc.oftc.net eklhad:xxx #speakup
    e19
    }

    function:skwho {
    # who is on speakup chat
    e18
    r !echo ":names #speakup"
    w
    e19
    }

My nickname on the #speakup channel has a password, my nickname on the #edbrowse channel does not.
thus ebirc doesn't need a password.

Using the r command to insert some text is temporary, and awkward, because scripts don't admit the a command yet.
This is a way to inject text into an empty buffer.
The script takes you to the receiving buffer, but since traffic is asynchronous, you have to hit return to see the members on your chat.

You can conect to many irc servers in parallel; performance will not degrade.
In this example I connect to two servers, using sessions 8 and 9, and sessions 18 and 19.
I frequent the first group more often, thus the convenient single-digit session numbers.

