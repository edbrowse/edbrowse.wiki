#  Accessing email from an imap server.

Edbrowse fetches email from a pop3 server and stores it on your computer,
in files that you name as you go.
It also sends email through an smtp server.
All this is documented in the edbrowse user's guide.
But edbrowse also has limited access to an imap server,
which is not documented, since it is a work in progress.
In fact it is a work that has come to a grinding halt, due to a bug in libcurl,
which we rely on for our internet protocols.
If the bug is fixed (some day), or if we find a way to work around it,
imap will mature as a feature, and will be documented in the users guide;
meantime it is described here.

The focus is on gmail as an imap server.
Edbrowse may not even work with other imap servers; it is largely untested.
Add a block like this to your .ebrc file.

    #  google mail imap
    mail {
        imap
        inserver = imap.gmail.com
        outserver = smtp.gmail.com
        secure
        login = you@gmail.com
        password = secret
        from = Your Name
        reply = you@gmail.com
    }

The imap line implies imap access rather than pop3 access.
It also implies nofetch, so that mail is not fetched
from this account through `edbrowse -f`.

If this block is the third email account in your .ebrc file,
then you can access the gmail imap server interactively by `edbrowse -f3`.
I get the following screen.

     1 INBOX, 0 messages
     2 [Gmail]/All Mail, 7 messages
     3 [Gmail]/Drafts, 0 messages
     4 [Gmail]/Important, 0 messages
     5 [Gmail]/Sent Mail, 0 messages
     6 [Gmail]/Spam, 7 messages
     7 [Gmail]/Starred, 0 messages
     8 [Gmail]/Trash, 16 messages
    Select a folder by number or by substring.
    Prepend - for just the unread messages. q to quit.

Type 6, or spam, or just spa, and edbrowse takes you through the 7 messages in the Spam folder.
It prints the subject, from, date, and size of each email,
and asks you what to do, similar to the pop3 client interface.
There are only a few options.
Type q to quit, n for the next message, d to delete,
or m to move this message to another folder.
Again, you can specify the destination folder by number or by name.
What you can't do is type space to read the body of the email.
This is because libcurl doesn't seem to fetch imap messages properly.
So you must decide what to do with the email based on subject and from,
which is often enough.
If the mail is truly spam then delete it.
If it is a false positive, move it to your inbox
and you will fetch it during your next gmail pop3 session.
When you have finished with the Spam folder, you might want to descend into
Trash, to delete those messages.
A message in All Mail cannot be deleted;
it must be moved to Trash and then deleted.
