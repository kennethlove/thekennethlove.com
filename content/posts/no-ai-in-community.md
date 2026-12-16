+++
title = "There's No AI in Community"
date = 2026-12-16
pubdate = 2026-12-16
lastmod = 2026-12-16
draft = false
tags = [ "AI", "Community" ]
categories = [ "Blog", ]
summary = "Is AI the dark energy of software communities?"
+++

> Come for the software, stay for the community.

If you've been in the Python or Django world for long, you've probably come
across this statement or one very similar. It's a very familiar refrain in those
spaces; people attend a PyCon or a DjangoCon because their company sent them or
it was in their hometown so they decided to attend. Maybe they saw it as a good
networking opportunity (it is!) and bought a ticket. They come to the event, see
all of the vendors in the expo hall, watch some talks, get pulled into an open
space, chat with Guido in the hallway without knowing it was him, and maybe even
attend sprints and get in their first open source pull request. Is this an
idyllic weekend spent with other Pythonistas? Yes. But it also happens. Maybe
not every single piece but talk to other attendees and you'll hear these stories
over and over again.

## Struggle and overcome together

Open source software quite often gets made for one simple reason: this was hard
for me to do but I figured it out and now I want to share it so someone else's
life is easier. A great example of altruism! Every language, framework, library,
tool, you name it ended up with a community around it. For a lot of these items,
that community was in message boards, IRC, Discord, or issue trackers.
Regardless of where it was, it ended up being a group of users with a wide
understanding of the project, who are able to help beginners, triage and solve
tickets, and act as subject matter experts if needed.

This multifaceted cooperation was, in my opinion, the magic sauce that made open
source so good [^1]. If you needed a thing, it probably existed and you could
use it for free. If the thing existed but you needed a new part to it, you could
make that yourself or ask/pay for help making it. If the thing didn't exist, you
could start it and someone else who needs it might pitch in. You could work in
isolation if you wanted but that doesn't usually work out well. Look at
cryptography before public keys for an example.

When we did solve a problem, it cascaded on to other projects and tools,
improving them as well. Another good example of "a rising tide lifts all boats",
wouldn't you say?

## Non-human partners

In my opinion, the adoption of AI, agents, whathaveyous, has made it easier to
do just about everything on your own. Well, on your own with your little army of
processes. They are a very interesting bit of technology and have shown some
very interesting results so far. I am _not_ anti-AI, I use it myself most days,
but that doesn't mean I don't have qualms. In fact, here's a scenario I find
myself struggling with, both literally and morally.

Your project just gave you an error message you've never seen before! You could
copy the error message, go to a relevant Discord channel, paste the error and
context, and wait for help. Or maybe you'd paste the error into a search engine
and end up on some Q&A platform. You read the post, the comments, maybe try a
suggestion or two, and then upvote or thank the poster when it works and you
understand it. Problem solved and some good vibes spread.

Or you could copy the error message and paste it into your harness' prompt. Your
AI buddy will head off to find out what the error means and how to fix it, make
changes to your codebase, and (hopefully) explain what you did wrong. Code
review gives you another chance to take in what the AI did so you can learn to
avoid that mistake in the future. If you can remember what you read in the
stream of text, that is.

## Gains with no benefits

In either situation, you're ahead. Your problem was solved. _My_ problem,
though, is the separation between you and the community that actually solved
your problem for you. If you just read the AI answer, how will you know that you
can rely on answers from Sam but be careful with Alex's answers? If you only get
the AI solution, how will you know that Nat has already written a plethora of
libraries around this exact problem space? How will you know to go read
everything Ty wrote so you can avoid the traps before you fall into them [^2]?
You've gained everything you needed but you didn't invest knowledge into
yourself or participation into the community.

Honestly, in my view, this is taking advantage of the open source community in
the same way that profitable companies, built on the back of open source
software, don't usually contribute back to that software in either time or
money. I'm an idealist, sure, but these both constitute theft in my book.

## Dark ages

There's a theory that dark energy is what is driving the accelerated expansion
of the universe. This energy is theorized to be responsible for the increased
amount of space there is between galaxies and other large scale structures. At
some point, this energy will have expanded space so much that we will no longer
be able to see other galaxies [^3].

That chipper image is what I'm afraid our current AI obsession might lead to. If
we no longer need to work together with other actual humans, if we no longer
rely on solving problems for the greater good and only for ourselves, will we
lose our communities? Why would someone write an open source library when they
could keep it secret and profit off of a hosted service or some application? Do
I need to write a book about a subject, sharing my gained knowledge with the
world, if the world can just summon something like that knowledge?

A part of what made the "dark ages" dark was a vast loss of knowledge, both the
access to and the sharing of. Due to many different factors, most of Europe
ended up in a place where it had to rediscover the works of Aristotle and
others. Thankfully Arab scholars had preserved and translated a large amount of
knowledge. Communities helping each other.

I don't want us to relegate our skills to machines. I don't want software to be
insular and fragile. Most of all, I don't want us to lose sight of each other.

[^1]: OK, yes, _this_ is idyllic. FOSS had and has _many_ problems, especially
  around representation, maintainer burn out, and more. I'm focusing on the net
  outcome at this point.

[^2]: Yes, the AI will likely have read Ty's posts but agents have a habit of
  using the most common approach, which is usually the footgun one. _You_ have
  to know to tell them to avoid the pitfalls.

[^3]: Not _us_ us, of course. In fact, the Earth won't even exist at that point
  so it's kind of moot. Hell, the Milky Way won't exist. Maybe the Doctor can
  show you.
