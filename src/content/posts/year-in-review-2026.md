+++
title = "Bringing Back the Fun of Computing"
pubDate = "2026-12-29"
description = "My random thoughts at the end of 2026"

tags = ["thoughts"]
+++

> [..] I hope we don’t become missionaries. Don’t feel as if you’re Bible
> salesmen. The world has too many of those already. What you know about
> computing other people will learn. Don’t feel as if the key to successful
> computing is only in your hands. What’s in your hands, I think and hope, is
> intelligence: the ability to see the machine as more than when you were first
> led up to it, that you can make it more.
>
> – Alan J. Perlis

12 months back, I had no idea how crazy my year of 2026 would be.

It did seem that my rollercoaster ride went on as I took my leap of faith into
the unknown. Being able to work on Rust full-time in Paris is already way out of
my imagination.

However, all those paled in comparison of the world outside of this small bubble
of mine moving on even faster every day. Dozens of chatrooms full of IT
professionals are filled with new advancements in the industry, just like
before, but yesterday's new JavaScript frameworks have been replaced by today's
new LLMs, agents, and their jargon: OpenAI's quota resets, Anthropic's risk
control strategies, Google's periodic table, bike-riding pelicans, and of
course, Millennium Prize Problems.

My small bubble is not untouched by this either: from agent-assisted history
rewriting and debugging, maintenance updates following agent-discovered security
vulnerabilities, automated farming of issues and PRs, to LLM-generated cold
emails applying for GSoC, and now there are even opinions that Rust is moving
too slow while suggesting that LLM would be the perfect solution to that. More
than ever before, this looks like a world where one can easily create (or hack
into) anything if you have the willingness.

LLMs and agents are now inevitable for anyone in IT, and we must somehow respond
to this new reality. This has caused a split among the IT people around me in
beliefs and opinions even: some claim that since prompts can be used to create
programs, they are essentially a new level of abstraction on top of programs,
and that it would be wiser to move up in the abstraction hierarchy. However,
what stance should I personally take? Should I let it slide under the pressure
caused by the ceaseless wave of new issues and PRs? What should the Rust
community do in general? In fact, I would argue this situation has made a
critical point clearer in a way which was not possible a while ago:

To me, the claim above is just like saying we should only care about the
messages a work of literature tries to convey and the beauty of the language
itself is not worth knowing about. As a self-taught programmer, making software
has always been personally interesting for its own sake. I have been taught
early on that programs are intrinsically human, as they [_must be written for
people to read, and only incidentally for machines to
execute_][sicp-1st-preface]; the most important thing I have learned from the
reviews of my rustup co-maintainer [`@djc`] is probably this: clearly and
intentionally decomposing the problem at hand is more important than coming up
with a technically correct solution. I still believe that all this has not
changed even in this new era.

[sicp-1st-preface]:
  https://sarabander.github.io/sicp/html/Preface-1e.xhtml#Preface-1e
[`@djc`]: https://github.com/djc

For years, I have been staying around for the love for programming itself as an
intellectual activity, and more importantly, for the consensus being shared in
the form of code among the community that pursues the craft of it:

> \[..\] we change them as our perception of the model deepens, enlarges,
> generalizes until the model ultimately attains a metastable place within still
> another model with which we struggle. The source of the exhilaration
> associated with computer programming is the continual unfolding within the
> mind and on the computer of mechanisms expressed as programs and the explosion
> of perception they generate. If art interprets our dreams, the computer
> executes them in the guise of programs!
>
> – Alan J. Perlis

I totally understand that [some](https://bun.com/blog/bun-in-rust) don't see
things this way and believe that shipping something within constraints and
marketing it well is the more important thing (and I have been observing their
[successes] and [failures] in the past year). My question would be, in
tomorrow's world, for those of us who have always been caring about the "boring
and limiting" abstraction layer of variables and braces, is there still an
option of not moving away from it?

[successes]:
  https://web.archive.org/web/20220824093845/https://twitter.com/oven_sh/status/1562248121656102914
[failures]: https://news.ycombinator.com/item?id=48904245

I don't yet have an answer to that question, but I hope we don't forget why we
are here in the first place in the world of 2027; let's code on and bring back
the fun of computing, and by doing so we may avoid [burnouts] and [keep the
lights on].

[burnouts]: https://jyn.dev/the-rust-project-has-a-burnout-problem
[keep the lights on]:
  https://blog.rust-lang.org/inside-rust/2026/01/12/what-is-maintenance-anyway#keeping-the-lights-on
