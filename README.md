# Shaul Khayyat

I build things that give me more power over my computer, and help me use my computer in exactly
the way I want. Each of these projects came from thinking - Wow! Wouldn't it be cool to have a tool 
to do all this! 

Now, there is a tool.

### Declarative systems

[**Shall**](https://github.com/SYKhayyat/Shall) — write down what a machine should have, and
`sync` makes the machine match. Packages are the largest kind and not the only one:
repositories, services, schedules, symlinks, OS and desktop settings, dotfile trees and
firewall rules are declared in the same grammar and converged by the same command, driving the
tools already installed. I have not found another program that does this without first asking
you to adopt an entire complex operating system; Shall lets you stay on your OS (and even lets
you keep your package manager).

### Hebrew writing

I write a lot of Hebrew. The tools for it are bad.

[**Ksav**](https://github.com/SYKhayyat/ksav) (כְּתָב, writing) is a Hebrew-first typesetting
and writing system built on the real [Typst](https://typst.app/) engine — a Word-like editor
where every Hebrew command is a genuine Typst function, so a real compiler lays the document
out instead of a browser approximating it. I know of no peer.

[**Girsa**](https://github.com/SYKhayyat/girsa) (גִּרְסָא, the text as received) is the other
half: a Torah library that assumes you are going to write something. You find a mekor (source)
while learning and send it to what you are writing, and the citation in the finished PDF still
opens the page it names three weeks later, on another machine, for whoever you sent it to.
[**sefer-crates**](https://github.com/SYKhayyat/sefer-crates) is the contract the two share.
Aside from working hand in hand with Ksav, it adds some nice features that other seforim readers
do not have.

### Lisp, and window managers

[**LatticeWM**](https://github.com/SYKhayyat/LatticeWM) is an infinite-grid window manager for
the [river](https://codeberg.org/river/river) Wayland compositor, written in Common Lisp, whose
layout model is a replaceable policy layer rather than the program itself.

### Phones nobody writes software for

I am frum and yeshivish (an observant Jew, from the yeshiva world), and in my community the
phone is a keypad phone by choice. No touchscreen, little memory, and almost nothing written
for it. Same rule as everything above: the software I wanted did not exist, so I wrote it.

[**OtzariaSonim**](https://github.com/SYKhayyat/OtzariaSonim) is a D-pad-driven seforim (Jewish
texts) reader that fits the books and the meforshim (commentaries) graph in about 850 KB.
[**SonimReader2**](https://github.com/SYKhayyat/SonimReader2) reads plain text and Org without a
touchscreen. [**Chovos Hayom**](https://github.com/SYKhayyat/Chovos_Hayom) tracks Torah learning
daf by daf on an append-only event log, where every count, streak and projection is a fold over
it.

### Also

[**clt**](https://github.com/SYKhayyat/clt), a branch-scoped task list that lives in your repo
and that your coding agent can write to. [**My Emacs
configuration**](https://github.com/SYKhayyat/emacs-config), literate and identical on NixOS,
Linux, Windows and macOS, split so the half that knows nothing about Hebrew is worth taking on
its own.

---

At CloudResearch I red-teamed and built bots that find gaps in some of the industry's best live
detection systems.

One semester from finishing a computer science degree. Always open to collaborate.

shaulyoelkhayyat@gmail.com
