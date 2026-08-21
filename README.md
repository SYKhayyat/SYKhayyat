# Shaul Khayyat

Systems and application software, mostly in Rust, Common Lisp and TypeScript. The recurring
interest is text: how you lay it out, how you address into it so that the address survives the
text being edited, and how much of it you can fit on a device with a few megabytes to spare.

At **CloudResearch** I red-teamed and built bots that find gaps in some of the industry's best
live detection systems.

### Declarative systems

[**Shall**](https://github.com/SYKhayyat/Shall) — write down what a machine should have, run
`sync`, and the machine matches. Packages are the big one but not the only one: repositories,
services, schedules, symlinks, OS and desktop settings, dotfile trees and firewall rules all
go in the same grammar and get converged by the same command, driving the tools you already
have installed. The goal is NixOS-style declarative config without moving to NixOS, or even
switching package managers.

### Hebrew writing

I write a lot of Hebrew. The tooling for it is thin.

[**Ksav**](https://github.com/SYKhayyat/ksav) (כְּתָב, writing) is a Hebrew-first typesetting
and writing system built on [Typst](https://typst.app/). It behaves like a word processor, but
every Hebrew command is a real Typst function, so the layout comes from a real compiler instead
of a browser's best guess.

[**Girsa**](https://github.com/SYKhayyat/girsa) (גִּרְסָא, the text as received) is the other
half: a Torah library that assumes you're going to write something. You find a mekor (source)
while learning and send it to whatever you're writing, and the citation in the finished PDF
still opens the page it names three weeks later, on another machine, for whoever you sent it to.
[**sefer-crates**](https://github.com/SYKhayyat/sefer-crates) is the contract the two share.

### Lisp and window managers

[**LatticeWM**](https://github.com/SYKhayyat/LatticeWM) is an infinite-grid window manager for
the [river](https://codeberg.org/river/river) Wayland compositor, written in Common Lisp. The
layout model is a policy layer you can swap out rather than the program itself.

### Constrained devices

D-pad only, no touchscreen, single-digit megabytes of headroom. I'm frum and yeshivish (an
observant Jew, from the yeshiva world), and in my community these are the phones people carry by
choice, so a fair amount of my application work targets them.

[**OtzariaSonim**](https://github.com/SYKhayyat/OtzariaSonim) is a D-pad-driven seforim (Jewish
texts) reader that fits the books and the meforshim (commentaries) graph into about 850 KB.
[**SonimReader2**](https://github.com/SYKhayyat/SonimReader2) reads plain text and Org files
without a touchscreen. [**Chovos Hayom**](https://github.com/SYKhayyat/Chovos_Hayom) tracks
Torah learning daf by daf on an append-only event log, so every count, streak and projection is
a fold over that log.

### Editors and smaller tools

[**rtl.nvim**](https://github.com/SYKhayyat/rtl.nvim) adds right-to-left support to Neovim for
Hebrew prose. Neovim has shipped the layout pieces for years; what was missing was anything to
decide when to turn them on, and the relevant options are scoped in a way that bites you as soon
as you open a second file. This is that glue, plus a straight account of where the ceiling is.

[**photocull**](https://github.com/SYKhayyat/photocull) measures where focus actually landed in
a photograph and shows its work, so checking a verdict takes a second instead of taking my word
for it.

[**clt**](https://github.com/SYKhayyat/clt) is a branch-scoped task list that lives in your repo
and that your coding agent can write to.

[**claude-skills**](https://github.com/SYKhayyat/claude-skills) is two skills for Claude Code:
one that argues about whether the code should exist at all, and one that explains a pull request
to a non-technical reader.

### Configuration

[**My Emacs config**](https://github.com/SYKhayyat/emacs-config) is literate and runs the same on
NixOS, Linux, Windows and macOS, split so the half that knows nothing about Hebrew is worth taking
on its own. [**My NixOS config**](https://github.com/SYKhayyat/nixOS_config) is the machine half:
one system closure, three desktop sessions to pick from at the greeter, and two boot
specialisations for offline work.

---

One semester from finishing a computer science degree. Always open to collaborate.

shaulyoelkhayyat@gmail.com
