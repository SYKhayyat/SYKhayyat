# Shaul Khayyat

I write systems and application software, mostly in Rust, Common Lisp and TypeScript. At
CloudResearch I red-teamed bot detection, where I built both the bots and the system that
improved them, and that pair went on beating a best-in-class detection stack continuously
rather than in one-off bypasses.

[**Shall**](https://github.com/SYKhayyat/Shall) is a declarative configuration engine. You write
down what a machine should have, you run `sync`, and the machine is made to match. Packages are
the obvious case, but repositories, services, schedules, symlinks, OS and desktop settings,
dotfile trees and firewall rules are all declared in the same grammar and converged by the same
command, driving whatever tools are already installed. The point is to get declarative
configuration without adopting NixOS, or even changing your package manager.

[**Ksav**](https://github.com/SYKhayyat/ksav) (כְּתָב, writing) is a Hebrew-first typesetting and
writing system built on [Typst](https://typst.app/). It behaves like a word processor, but every
Hebrew command is a genuine Typst function, so a real compiler lays the document out instead of a
browser approximating it. I write a lot of Hebrew, and the tooling for it is thin.

[**Girsa**](https://github.com/SYKhayyat/girsa) (גִּרְסָא, the text as received) is a Torah
library that assumes you are going to write something. You find a mekor (source) while you are
learning and send it to whatever you are working on, and the citation in the finished PDF still
opens the page it names three weeks later, on another machine, for whoever you sent it to. It
shares its foundations with Ksav through [**sefer-crates**](https://github.com/SYKhayyat/sefer-crates).

[**LatticeWM**](https://github.com/SYKhayyat/LatticeWM) is an infinite-grid window manager for
the [river](https://codeberg.org/river/river) Wayland compositor, written in Common Lisp. Its
layout model is a policy layer you can replace rather than the program itself.

[**comtai**](https://github.com/SYKhayyat/comtai) is a task list that lives in your repository and is
scoped to the branch, so it travels with the work and your coding agent can write to it.

A few smaller things. [**rtl.nvim**](https://github.com/SYKhayyat/rtl.nvim) adds right-to-left
support to Neovim for Hebrew prose; Neovim has shipped the layout primitives for years, but
nothing ever decided when to turn them on, and the options are scoped in a way that bites you the
moment you open a second file. [**photocull**](https://github.com/SYKhayyat/photocull) measures
where focus actually landed in a photograph and shows you where it looked, so you can check a
verdict rather than trust it. [**claude-skills**](https://github.com/SYKhayyat/claude-skills) is
a pair of skills for Claude Code, one that argues about whether the code should exist at all and
one that explains a pull request to a reader who is not an engineer.

I also write for keypad phones, which give you a D-pad, no touchscreen and single-digit megabytes
to work in. [**OtzariaSonim**](https://github.com/SYKhayyat/OtzariaSonim) is a seforim (Jewish
texts) reader that fits the books and the meforshim (commentaries) graph into about 850 KB.
[**SonimReader2**](https://github.com/SYKhayyat/SonimReader2) reads plain text and Org files
without a touchscreen. [**Chovos Hayom**](https://github.com/SYKhayyat/Chovos_Hayom) tracks Torah
learning daf by daf on an append-only event log, so that every count, streak and projection is a
fold over that log.

My [**Emacs configuration**](https://github.com/SYKhayyat/emacs-config) is literate and runs the
same on NixOS, Linux, Windows and macOS, split so that the half which knows nothing about Hebrew
is worth taking on its own. My [**NixOS configuration**](https://github.com/SYKhayyat/nixOS_config)
is the machine half of that setup.

BS Computer Science, Touro University, expected February 2027. Always open to collaborate.

shaulyoelkhayyat@gmail.com
