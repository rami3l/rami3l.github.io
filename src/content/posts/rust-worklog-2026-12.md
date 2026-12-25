+++
title = "Rust Maintainer Monthly Report: December 2026"
pubDate = "2026-12-25"
description = "My 5th month of MiR: Bringing rustup into 2027"

tags = ["Rust", "rustup"]
+++

> This post belongs to a series of monthly reports about my daily work on Rust
> as a full-time [MiR][Maintainer in Residence] with a focus on [rustup]. Please
> feel free to check out my previous posts on [`#rustup`] as well if you are
> curious about the background :)

[rustup]: https://github.com/rust-lang/rustup
[`#rustup`]: /tags/rustup
[Maintainer in Residence]:
  https://rust-lang.github.io/rfcs/3931-rfmf-rust-foundation-maintainer-fund.html#expectations-placed-on-maintainers-in-residence

## Overview

Phew, time flies! It is already the end of 2026 within a blink of an eye.

My focus this month has mostly been on cutting the emergency release, making
more progress on the governance front, as well as gathering the remaining pieces
of the puzzle for [Process-Safe Rustup]'s PoC.

## Maintenance

It feels even a bit unfortunate to say this at this point, but my headline of
this month remains to be a patch release. Rustup
[v1.29.4](https://blog.rust-lang.org/2026/12/17/Rustup-1.29.4/) happened earlier
this month in response to [_Rust, Post-Quantum Cryptography, and You_], where
PQC is now prioritized in both rustls and OpenSSL-backed TLS support.

[_Rust, Post-Quantum Cryptography, and You_]:
  https://rustfoundation.org/media/rust-post-quantum-cryptography-and-you/#toolchain

Of course, apart from that, I have also worked on other various topics during
this month, including notably:

- [rustup#5300]: Relaxing the restrictions on the `toolchain` field of
  `rust-toolchain.toml`. Previously, fully qualified toolchain names were
  outright rejected due to portability concerns, but now they are allowed since
  the portability gate is delegated to the `--force-non-host` flag in
  `rustup install`. This goes hand-in-hand with my proposal of introducing an
  [explicit override syntax](https://github.com/rust-lang/rustup/issues/5025),
  which will allow indirectly referring to an active toolchain specified
  elsewhere (e.g. `cargo +file=<path>` to refer to the TOML file at `<path>`) to
  bring more flexibility in toolchain overriding.

- [rustup#5318]: Laying the foundation of deduplicating rustup's `--help`
  strings and its Markdown documentation. For many years, rustup's documentation
  has been scattered in multiple places, which is not only a maintenance burden
  but also a source of inconsistency. This patch allows rendering reusable
  Markdown sources in both `mdbook` and `clap`, enabling a single source of
  truth for further documentation improvements.

[rustup#5300]: https://github.com/rust-lang/rustup/pull/5300
[rustup#5318]: https://github.com/rust-lang/rustup/pull/5318

## Project Goals

### [Process-Safe Rustup]

As [promised](/posts/rust-worklog-2026-11/#process-safe-rustup), the final
milestone of the current PoC stage is now complete: upon any modification action
of an old-style toolchain, rustup will now automatically migrate it to a
new-style one backed by a reference to somewhere inside the toolchain pool.

This design is not without caveats though: old-style toolchains are inherently
not process safe, and thus process safety during the migration is not
guaranteed. I could have added a pedantic migration-specific mutex, but I think
given the rarity of this scenario, it might not be worth the complexity; also,
once the migration is complete, it will be all uphill from there.

There is still a lot of cleanup work to be done and a lot more to be handled
during the upstreaming process afterwards, but what a nice conclusion to the
current milestone in the progress of pulling off the seemingly impossible task
for over a decade!

[Process-Safe Rustup]:
  https://rust-lang.github.io/goals/2026/process-safe-rustup.html
[PoC]: https://github.com/rami3l/rustup/pull/2

## Community Building

Continuing from [last month](/posts/rust-worklog-2026-11/#community-building), I
am glad to announce that our [new charter] has been accepted by [`t-rustup`] and
is now officially in effect! This is a major milestone for the governance of the
project, and I can't wait to see what interesting changes I will be able to
bring to rustup within this framework :)

Also, regarding the ongoing wave of (mostly LLM-powered) [issue/PR farming], I
started to think it might be a good idea to crystalize our agent-specific rules
in an [`AGENTS.md`](https://agents.md), following the prior art in both `rust`
and `clippy` repos. With the kind help from [`@jyn514`] and [`@blyxyas`], I have
been working on a [rustup#5324](https://github.com/rust-lang/rustup/pull/5324)
by adapting the existing texts to the reality of rustup. Although I would expect
that there might be some extra verification steps to be made to ensure quality
of the document and the effectiveness of the rules it describes before merging,
I am confident that this will be a good start for the upcoming year.

[`@jyn514`]: https://github.com/jyn514
[`@blyxyas`]: https://github.com/blyxyas
[issue/PR farming]: /posts/rust-worklog-2026-11/#pr-farming-and-the-churn
[new charter]: https://github.com/rust-lang/rustup/pull/5258

## Taking a Break & Looking Forward

I also took the opportunity for a break this month to recharge and reflect. So
far it has been a super valuable experience, as I can leave quite a lot of my
bandwidth to reflecting on my workflow and planning for what is ahead.

On the one hand, I took some time during the break to discover new options and
experiment with new ideas regarding the developer environment I would use:
playing with my Neovim setup, tweaking [`clavy`], exploring
[NixOS Desktop](https://hachyderm.io/@rami3l/117832489156492999)... As the
Chinese saying goes, "grinding your chopper won't delay the cutting of
firewood": I am excited to see what these explorations can bring to my work next
year!

[`clavy`]: https://github.com/rami3l/clavy

On the other hand, I have come up with some resolutions for my MiR work in 2027.

For rustup, I'm primarily looking forward to:

- Making the onboarding experience better for users and developers alike,
  probably starting with the [project identity].
- Attracting more contributors to the project and building a more sustainable
  maintenance bandwidth for the long term.
- Making the release process much smoother especially with patch releases since
  they are expected to happen way more often than ever before.
- Carefully introducing more features that compose well, while eliminating the
  long-standing rough edges that slow down our users, developers, or both.

For Rust in general, I would like to enrich my understanding of different
official and especially `t-devtools` projects by diversifying my contributions
even more across the `rust-lang` GitHub organization.

[project identity]: /posts/rust-worklog-2026-11/#community-building

## Conclusion: The Elephant in the Room & Acknowledgements

Quite rarely in rustup's history have we ever had to cut a v1.xx.4. Combined
with the fact that we have bumped the patch version 3 times in a row in 26Q4, it
looks pretty much like a warning sign to me.

Needless to say, this is quite related to the LLM "revolution" we have been
talking endlessly about. Personally, the LLM has been a real productivity boost
from time to time, but sadly it has mostly been consuming a lot of people's
already limited bandwidth on Rust and OSS in general, myself included. Thus, I
am really worried about the potential burnout caused by this. Moving forward, I
can see the relevant churn coming up even more frequently in the next few
months, so I will try to further improve our workflow in response to that new
situation; on the other hand, I would assume that something fundamental has to
be changed within the OSS community in terms of governance as well, and I am not
entirely sure what that might be.

Nonetheless, I'm glad to have found many friends fighting with me on the same
side: I would like to again express my gratitude to the Rust Foundation,
[`t-funding`], [`t-rustup`] and many others for having made my dream of being a
full-time Rust maintainer come true in 2026. I still believe 2027 will be a way
more colorful year for Rust and rustup :)

Many thanks for reading this post, and have a wonderful holiday season!

[`t-funding`]: https://rust-lang.org/governance/teams/#team-funding
[`t-rustup`]: https://rust-lang.org/governance/teams/#team-rustup
