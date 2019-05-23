[https://www.nasa.gov] comes up empty, why?
Here is an example of debugging problems with edbrowse javascript, and it's not for the faint of heart.

On a separate note, why is nasa.gov so complicated, requiring megabytes of javascript?
It's  a readonly site that just disseminates information!
You don't buy things, you don't check your bank account, you can't even log in.
As Avril Lavigne says, "Why'd you have to go and make things so complicated?"

1. Browse the site with

	db3
	dberr
	dbev
	db>l3
	b

Look at l3 and note the many errors.
One is suspicious in that it is at the very beginning of the onload code, whence the rest of the onload code doesn't run.

	DOM Helper could not find valid URL parsing mechanism

Let's see what causes that error.

2. Browse with deminimize set.
showscripts() and save the deminimized scripts.

	$ss[2].data ^> nasa.js
	...

I saved 11 js and css files this way, perhaps more than I needed but I do so many test runs I didn't want to hit the nasa.gov server over and over again.
Sometimes they lock you out if you knock on their door too many times.

3. Save the base file https://www.nasa.gov to a file called base.
This is the unbrowsed base.
Be sure to add a line to this file

	<base href=https://www.nasa.gov>

so it still thinks it's on the nasa website.

4. Make symbolic links from my local website to all the files I saved in (2).
I run a local website, eklhad.net, out of my own machine, so not to bother anyone else.

	ln -s ~/progs/edbrowse/src/temp/nasa/nasa.js www/nasa.js
	...

I did this for all 11 files.

5. In the base file, change the script references to my own files:
https://www.nasa.gov/nasa.js becomes http://www.eklhad.net/nasa.js etc.

6. browse the base file and verify it acts the same as browsing out of the nasa website.
We now have a local copy of almost all the files, certainly the important ones.
edbrowse is fetching js and css files from my computer.
They are expanded so at least somewhat readable.
Always browse this way

	db3
	dberr
	dbev
	db>l3
	timers
	b

When browse is done and the site doesn't work, again, still, type db> to stop logging output,
then jump to jdb to look around.

There is an iterative process of making changes, browsing, looking, making changes, etc.

7. The suspicious error is only in one place, fortunately.
Just before the error is thrown, add some lines to capture the local variables, that we otherwise can't see.

	window.e = e, window.n = n, window.z = z;

You have to say window. because they have "use strict".
Browse again, jump to jdb, and look at the local variables just before the error.
Now maybe we can see what is causing the error; or maybe not.

Let's say one of the variables is undefined and that causes the trouble.
Perhaps n is undefined.
n was passed into this function as a parameter, so we need to see who called this function and where n came from.
The function probably has an incredibly unhelpful name like e(a,t,n).
If so, it is probably called from another function at the same scope.
Perhaps z() just before it or y() just after it etc.
If so, then step back and capture some of the local variables in y() just before it calls e().
You may have to repeat this process.

8. Along my travels I found a function e() that wasn't called at the same scope, but rather

	j.prototype.foobar = e

so now I have to look for calls to anything.foobar().
There are a dozen, no idea which call led to this error.
So I do this.
Before each call to this.foobar(), I insert a debug print with the line number.
edbrowse has a handy way for this that most people don't know about.

	s/^/alert("line " + %line);/

%line is turned into the line number.

So ok, browse again, this time don't do db>l3.
The debugging statements and my alerts have to flow together on the screen.
So I see the line number of the call that eventually leads to the error.
Again, capture local variables before this call, investigate them with jdb, figure out the problem.

9. I stepped back through many function calls in this way, and realized it was going down a path it shouldn't be going down,
because a node had no children and it thought it had children.
That's because a test didn't work the way it should, the test being

	if(node.firstChild === null)

I return undefined when there are no children, it's suppose to be null.
I read the spec and yes it's suppose to be null.
Oops. They are different animals.
Note that undefined == null works; but undefined === null doesn't work.
So I changed a line of code, firstChild with no children now returns null.
Commit 5bd24b62c5e36dc19ec62b284bea77affe5f75dd.
Now null === null, and it goes down the correct path, and doesn't throw that error, and marches on, and populates the screen with real information.
Nasa is back!

