---
layout: post
title:  '"Only My Laptop is Space Capable"'
date:   2026-12-26 08:00:00 +0000
categories: [tools]
comments: false
---

My internet goes to space and back. A Starlink dish on my house beams it up to a satellite, a few satellites pass it along, and it comes down at another dish a few hundred miles away.

On Christmas Day, when I was explaining to my brother what I was working on, I heard myself say that one of my computers did not have a work permit for outer space. Only my laptop, I told him, was space capable. That is what I said, out loud, to another person.

My laptop had been working over the internet, through space, for days. The server in the closet, on the same router, the same cable run and the same dish, could not.

There is no such thing as space capable. A computer has no idea its internet goes through space. Nobody sells a space-rated laptop (I think). But I had measured it myself, and GitHub would not let one of my computers do work in space, so there was nobody to argue with.

&nbsp;

Picture little workers running around inside a computer, doing things. An ordinary computer has about 16 of them. The server in the closet has 64, and a few hundred terabytes of data.

My laptop had turned into a toaster the last three days, as all it did was work, and it could use some help. The server was well equipped, so I gave it a new job: doing chores for GitHub, the site where my projects live. The workers' foreman, a little program called a runner, phones GitHub, asks "any jobs for us?", and hands out whatever comes back.

The first job was the easiest there is, a hello to let projects know the 64 workers are ready to work, and it sat there for ages before anyone picked it up.

Seen from GitHub, the server was blinking: connected for about a minute, missing for a little less, round and round. It was asking for jobs, just like the laptop, and on its end all looked normal.

Here is the thing to know. When the runner asks "any jobs?", GitHub does not answer straight away. It holds the line and says nothing for about 50 seconds, on purpose, because it is waiting to see if a job turns up. Remember that.

&nbsp;

Before blaming space, I questioned everyone on the ground. The container the runner lives in, a kind of sealed box: innocent. The server itself: innocent. It still thought the call was going well, right up until somebody outside cut it. The router: it does hang up on quiet calls, but only after a couple of hours.

That left the sky.

So I ran a simple test. From the server I made two calls, and stayed silent on each for a full minute. The one to the dish was still connected. The one out past the dish, through Starlink's network, was cut.

Starlink has many customers share one public address, like a big office sharing one phone number. Somewhere up the line, an operator at a switchboard keeps a little note saying which call belongs to which desk. When a call goes quiet, the note goes in the bin, and nobody is told. I timed it: by 50 seconds of silence, the note was gone.

And GitHub, remember, goes quiet for about 50 seconds.

(I can't tell you which piece of Starlink's network does the forgetting. I blame the satellites because they can't hear me.)

&nbsp;

So why was the laptop space capable? You know the friend who says "mm-hm" and "yeah" all the way through a phone call, so you never have to ask whether they are still there? The laptop is that friend. It was set to murmur a tiny "still here" on every call after 20 seconds of quiet. It did not come that way, and nobody remembers changing it.

The server in the closet is the other kind of friend, the one who listens in complete silence until you say "hello? are you there?" On its system, every program has to decide for itself to say "still here", and the runner never does. So the operator, hearing nothing, tidied the note away.

Space capable, it turns out, means chatty.

The cure is a tiny helper called `libkeepalive`. Think of it as someone sitting beside the server, nudging it in the ribs whenever a call has been quiet for 20 seconds: say something. The blinking stopped, and the hello job was picked up in seconds.

&nbsp;

Nobody did anything wrong. GitHub is a slow talker who likes a long, thoughtful pause. Starlink is an operator with a short memory. Each is perfectly reasonable alone. But put a slow talker on a forgetful line, and the only calls that survive belong to whoever keeps saying "mm-hm".

Which means I was right, and that is the annoying part. The server in the closet was not space capable. It was too polite: it waited quietly for its answer, and space forgot it was there.

It is space capable now. It has 64 workers, a few hundred terabytes of data, and one new habit: whenever things go quiet for 20 seconds, it says "still here".

---

**Similar reading:** [The case of the 500-mile email](https://www.ibiblio.org/harris/500milemail.html), by Trey Harris.
