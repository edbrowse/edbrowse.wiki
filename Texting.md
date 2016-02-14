# SMS Messaging (AKA Texting) with Edbrowse

Written by Karl Dahlke.

My three kids are often not near their computers,
but I like to stay in touch with them in real time,
and texting is the perfect way to do that.
We happen to be on sprint, which works really well.
If my daughters number is 2485551111,
then I text her by sending email to

```
2485551111@messaging.sprintpcs.com
```

Because of the way edbrowse works, every mail out has to have a subject line,
but if there are no words after "subject:" then the generated email has no subject.
This is appropriate when sending a text.
The body of the message contains the text,
but it is cut off at 120 characters, so be brief.
Use sm- to suppress the .signature file.
It would probably be cut off anyways.

When she replies it could come from the same address,
or sometimes from this address if she has a smart phone:

```
2485551111@pm.sprint.com
```

These are good lines to have in your address book.

<p></p>

    # text to my daughter Beth and get replies therefrom
    bethtxt:2485551111@messaging.sprintpcs.com
    bethpm:2485551111@pm.sprint.com

AT&T is just as easy:
`2485551111@txt.att.net`.
Other companies that use the AT&T network, such as Consumer Cellular, work the same way.
However, on some phones these text messages do not thread properly -
they do not come from one source email address and are not grouped together in a thread.
Sending to mms.att.net often solves this problem,
although such texts count as data, rather than traditional texts.
Boost Mobile clients can use
`2485551111@sms.myboostmobile.com`.
Metro PCS clients receive texts via
`2485551111@MyMetroPcs.com`, with return texts sometimes coming from `+12485551111@tmomail.net`.
Try this page for a more up to date list.

[http://www.emailtextmessages.com]

If all you have is a cell number and don't know the carrier
you might start with
[txtdrop.com](http://www.txtdrop.com).
This is an easy, edbrowse friendly site.
If that works and they reply,
then you've got a handle on the email / texting interface.

The following function sends and discards a text, assuming you don't want to keep it any more.
+ is important here; if it doesn't send you might want to try again later.
This assumes a 2 line buffer, the to: line and the text.
Subject: is inserted before sending, because edbrowse requires a subject line
even if it is empty.

    #  Send a text and quit.
    function+text {
        1s/$/\nSubject:/
        sm-
        bw
        q
    }

