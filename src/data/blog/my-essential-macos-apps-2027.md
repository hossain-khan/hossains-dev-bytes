---
title: "My Essential macOS Apps in 2027"
pubDatetime: 2027-01-02T04:15:51Z
description: "My running list of new and modern macOS apps I use in 2027 for coding, terminal workflows, on-device dictation, system monitoring, and tracking video games."
tags: ["macos", "apps", "productivity"]
featured: false
draft: false
---

With a new year here, I wanted to start a fresh list of new and modern macOS apps I have been reaching for lately. This is meant to be a living post that I will keep updating as I try new tools and stick with the ones that earn a spot throughout 2027.

I am still using most of the apps from my [2026 macOS apps list](/posts/my-essential-macos-apps-2026/) (like Fork, Android Studio, Pixelmator Pro, and OrbStack), so I am not repeating all of them here. This post focuses on the newer additions.

## Rex

I started moving my terminal workflow over to Rex recently, and it has quickly become one of my most-used apps. It is built by Superlogical (founded by Mitchell Hashimoto) on top of the `libghostty` core, pairing a native terminal frontend with a persistent server-side multiplexer.

What makes it stand out for me is how well it fits coding agents and long-running work. Sessions stay alive across restarts and disconnects, splits and tabs restore cleanly, and the built-in `rex` CLI lets scripts and agents open panes, run commands, and read output directly. There is also native Tailscale support and companion mobile apps if you ever want to check in on a session away from your desk.

https://superlogical.com/

## Stats

I like keeping an eye on CPU, memory, network, and battery without having to open Activity Monitor every time something feels slow. Stats is a free, open-source menu bar monitor that covers all of that cleanly and runs natively on Apple Silicon.

You can toggle individual modules on or off and pick whether they show compact numbers, graphs, or text in the menu bar, so it stays out of the way until you actually need it. It is also easy to install and keep updated with Homebrew (`brew install stats`).

https://mac-stats.com/

https://github.com/exelban/stats

## VocaMac

I just picked up VocaMac and wanted to include it right away since local voice-to-text has become a genuinely useful part of my day-to-day workflow. It is a free, open-source menu bar app built for Apple Silicon that handles dictation completely on-device - no account, no subscription, and no audio leaving the Mac.

You hold a hotkey, speak, and the text shows up wherever your cursor is. It supports multiple local speech engines (like Whisper via WhisperKit, NVIDIA Parakeet, and Apple Speech), custom vocabulary for technical terms, and basic spoken formatting for punctuation and emojis.

https://vocamac.com/

https://github.com/VocaHQ/vocamac

## GameTrack

Not strictly a dev tool, but it has earned a spot on my Mac anyway. GameTrack is basically a clean backlog and library tracker for video games, with native sync across Apple devices.

I use it to keep track of what I am playing, queued up, or finished, and it can pull in libraries and playtime from Steam, PlayStation, Xbox, Nintendo, and a few other platforms. It is free for the core tracking features, with an optional GameTrack+ upgrade for extras like custom lists and price alerts.

https://gametrack.app/

---

I will keep adding to this list as I discover (or drop) apps over the course of 2027. If you know a great modern macOS app worth trying, feel free to share it via a GitHub issue. Happy tinkering!
