# Hi!

I'm a software engineer with over a decade of experience in the Web and FOSS ecosystems.

My CV is available at https://egasimus.github.io/; some other things I've worked on are listed below.

## Rust

|Created|Updated|What|Why|
|-------|-------|----|-----------|
|2024|2026|unnamed stealth mode project|Not on GitHub. Involves real-time audio and MIDI under Linux with JACK.|
|![](https://img.shields.io/github/created-at/egasimus/dop?color=123&label=)|![](https://img.shields.io/github/last-commit/egasimus/dop?color=123&label=)|[dop](https://github.com/egasimus/dop)|Minimal, local-first habit tracker. Lets you define positive and negative actions and count them from the command line.|
|![](https://img.shields.io/github/created-at/egasimus/mpcemu?color=123&label=)|![](https://img.shields.io/github/last-commit/egasimus/mpcemu?color=123&label=)|[mpcemu](https://github.com/egasimus/mpcemu)|Emulator of [NEC V53 CPU](https://en.wikipedia.org/wiki/NEC_V20), as used in [AKAI MPC2000XL](https://www.vintagesynth.com/akai/mpc2000). I've implemented about half of the instruction set - it runs the MPC3000 ROM about as far as printing the initial boot string.|
|![](https://img.shields.io/github/created-at/egasimus/hfedisk?color=123&label=)|![](https://img.shields.io/github/last-commit/egasimus/hfedisk?color=123&label=)|[hfedisk](https://github.com/egasimus/hfedisk)|Partial implementation of HFE disk image format used by the [Gotek HxC floppy emulators](https://hxc2001.com/docs/gotek-floppy-emulator-hxc-firmware/pages/emulation-from-images.html), like the one I have in my S3000XL sampler. Used by `dawless` to load drum kits into that old beast.|
|![](https://img.shields.io/github/created-at/egasimus/laterna?color=123&label=)|![](https://img.shields.io/github/last-commit/egasimus/laterna?color=123&label=)|[laterna](https://github.com/egasimus/laterna)|Renders piano rolls to the terminal. Used by `dawless` when browsing Electribe patches.|

## Zig

|Created|Updated|What|Why|
|-------|-------|----|-----------|
|![](https://img.shields.io/github/created-at/egasimus/midichka?color=123&label=)|![](https://img.shields.io/github/last-commit/egasimus/midichka?color=123&label=)|[midichka](https://github.com/egasimus/midichka)|MIDI message router and processor. I got as far as some of the TUI, ran against an actual [compiler bug in Zig 0.x](https://github.com/ziglang/zig/issues/6446) and moved on to other things. At least I got to write some Zig, which was fun!|

## ECMAScript (JS/TS)

|Created|Updated|What|Why|
|-------|-------|----|-----------|
|![](https://img.shields.io/github/created-at/egasimus/dothot?color=123&label=)|![](https://img.shields.io/github/last-commit/egasimus/dothot?color=123&label=)|[dothot](https://github.com/egasimus/dothot)|**NodeJS.** CommonJS hot reloading by purging the `require` cache on file change. Add some late binding and clever state-management, and Node becomes live-codable. Made obsolete by the prevalence of ESM which [still does not support this](https://github.com/nodejs/node/issues/49442#issuecomment-1787708180).|
|![](https://img.shields.io/github/created-at/egasimus/redux-helper?color=123&label=)|![](https://img.shields.io/github/last-commit/egasimus/redux-helper?color=123&label=)|[redux-helper](https://github.com/egasimus/redux-helper)|**React.** My attempt at making [React Redux](https://react-redux.js.org/) less annoying to use. Made obsolete by the prevalence of React Hooks as a preferred state-management mechanism.|

## Haskell

|Created|Updated|What|Why|
|-------|-------|----|-----------|
|![](https://img.shields.io/github/created-at/egasimus/xmonad-equalspacing?color=123&label=)|![](https://img.shields.io/github/last-commit/egasimus/xmonad-equalspacing?color=123&label=)|[xmonad-equalspacing](https://github.com/egasimus/xmonad-equalspacing)|I'm quite proud of being able to figure this one out while having absolutely zero idea what I was doing. I miss [XMonad](https://xmonad.org/)! I haven't used it in many years, but I fondly remember its workspace switching behavior when coding on dual displays.|

## C

|Created|Updated|What|Why|
|-------|-------|----|-----------|
|![](https://img.shields.io/github/created-at/egasimus/postmelodic?color=123&label=)|![](https://img.shields.io/github/last-commit/egasimus/postmelodic?color=123&label=)|[postmelodic](https://github.com/egasimus/postmelodic)| A musical instrument that chops samples and lets you juggle them over [OSC](https://en.wikipedia.org/wiki/Open_Sound_Control). An early low-level project I'm rather proud of - even though it seems to have succumbed to bitrot since I last looked at it.) Pen and paper helped immensely to keep the pthreads straight around [JACK](https://jackaudio.org/)'s lock-free ringbuffer.|

* See [my source repo list](https://github.com/egasimus?tab=repositories&q=&type=source&language=&sort=) for more things I haven't documented here yet.

# Paradigms and inspirations

Some resources I find notable.

* [Naur85: Programming as Theory Building](https://pablo.rauzy.name/dev/naur1985programming.pdf)
* [What AI users intentionally overlook](https://whynoai.info/)
* [Integrated Tech Solutions](https://youtu.be/16bvojX4cks?list=PLobWV82dCKm-Lk9Tm6wsSeQW7mLOP0nLs)
