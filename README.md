# Where There’s Smoke · 烧着呢

A free Mac menu bar app for people who use Claude Code. While Claude works, incense burns in a little bronze burner in the corner of your screen. A bell rings when it’s done, and the stick snaps if Claude dies halfway.

**[Download and instructions](https://jasonyeyuhe.github.io/where-theres-smoke/)** in English, 简体中文, 繁體中文, 日本語, 한국어, Deutsch, Français and Español.

![Incense burning in a bronze burner in front of a terminal window](share.jpg)

- Mac with Apple silicon, macOS 14 or later. Only tried on one MacBook Pro with M5 and macOS 27.3, with Claude Code 2.1.358.
- It only sees Claude Code running on the same Mac, with its folder in the usual place (~/.claude). It makes no sound when Claude stops midway to ask you something, or while your display is asleep. The length of a stick says nothing about how much work is left.
- By default the bell also rings after an error or when you stop Claude yourself. A setting can tell these apart most of the time. It adds two entries to Claude’s settings file, after showing them to you and only if you agree.
- It never goes online and never reads your conversations. It looks at the session status that Claude Code keeps on your Mac, which isn’t an official interface, so a future Claude Code may break it.

This repository holds the download page and the [installer](https://github.com/JasonYeYuhe/where-theres-smoke/releases/latest), not the source code. Found a problem? [Open an issue](https://github.com/JasonYeYuhe/where-theres-smoke/issues).

A personal project, not affiliated with Anthropic or Apple. Claude is a trademark of Anthropic.
