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

[**shtar**](https://github.com/SYKhayyat/shtar) is a configuration tool whose config file is a
Common Lisp program. You write the statements that shall be true, it probes each one and makes the
missing ones true, and it can compile the whole run into one shell script for machines that do not
have shtar.

[**Sefer**](https://github.com/SYKhayyat/sefer) is two programs in one repository, built for writing
Torah. **Ksav** (כְּתָב, writing) is a Hebrew-first typesetting and writing system built on
[Typst](https://typst.app/). It behaves like a word processor, but every Hebrew command is a genuine
Typst function, so a real compiler lays the document out instead of a browser approximating it. I
write a lot of Hebrew, and the tooling for it is thin. **Girsa** (גִּרְסָא, the text as received) is
a Torah library that assumes you are going to write something. You find a mekor (source) while you
are learning and send it to whatever you are working on, and the citation in the finished PDF still
opens the page it names three weeks later, on another machine, for whoever you sent it to. The two
are built on shared crates that live alongside them.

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

My [**Emacs configurations**](https://github.com/SYKhayyat/emacs-configs) are three profiles (Hebrew
notes, English notes and code) over one shared set of modules. They manage their own packages, so
they need no Nix. My [**NixOS configuration**](https://github.com/SYKhayyat/nixOS_config) is the
machine half of that setup.

BS Computer Science, Touro University, expected February 2027. Always open to collaborate.

shaulyoelkhayyat@gmail.com
