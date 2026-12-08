---
title: "New release: 2.0.3"
author: foosel
date: 2026-12-08 12:20:00 +0100

contributors:
- jacopotediosi

security:
- "[immanuwell](https://github.com/immanuwell)"
- "[fizzbeom](https://github.com/fizzbeom)"
- "[youpengl](https://github.com/youpengl)"
- "[egemenio](https://github.com/egemenio)"

tags:
- release

summary: "The third bugfix release for 2.0.x, fixing some issues reported since the release of 2.0.0."

release: 2.0.3

stable:
  tag: 2.0.0
  link: /blog/2026/11/16/new-release-2.0.0/
  headsups: true
---

The past few weeks I've gotten some more reports on 2.0.x, and have been quite busy fixing them in order to prepare 2.0.3 for you:

> **🔒 Security fixes**
> 
> - **Serial G-code injection via newline in printer-storage upload filename**, severity Moderate (4.8): OctoPrint versions up until and including 2.0.2 contain a vulnerability that allows an authenticated attacker with `FILE_UPLOAD` permission to upload a file with a manipulated filename to an already connected printer with active printer storage that can be used to inject GCODE commands into the printer, even if the user does not have `CONTROL` permissions.
> 
>   See also [the GitHub Security Advisory](https://github.com/OctoPrint/OctoPrint/security/advisories/GHSA-5rrm-jgq6-q357). A CVE has been requested from GitHub but not yet been provided.
> - **RCE in OctoPrint via unsanitized input in quoted event handlers**, severity High (7.5): OctoPrint versions up until and including 2.0.2 contain a vulnerability that allows an authenticated attacker to upload, copy or move a file under a specially crafted filename that will allow arbitrary command execution if said filename becomes included in a command defined in a system event handler while already quoted, and said event gets triggered.
> 
>   If no event handlers executing system commands with uploaded/added/deleted filenames as parameters have been configured, this vulnerability does not have an impact.
> 
>   This also only affects event handlers that have `shell` mode enabled.
> 
>   Note that this is similar to [CVE-2025-58180](https://github.com/advisories/GHSA-49mj-x8jp-qvfc), whose fix didn't mitigate the issue in quoted strings.
> 
>   See also [the GitHub Security Advisory](https://github.com/OctoPrint/OctoPrint/security/advisories/GHSA-mjp6-rj4p-85g7). A CVE has been requested from GitHub but not yet been provided.
> - **XSS possible via printer file list & file deletion confirmation**, severity Low (1.0): Treated as bug due to severity, see [#5508](https://github.com/OctoPrint/OctoPrint/issues/5508).
> 
> **✨ Features & improvements**
> 
> *Core*
> 
> - Show warning about incompatibility of connector plugins with [OctoKlipper](https://plugins.octoprint.org/plugins/klipper/), if that and at least one connector besides the stock serial one is detected.
> 
> *Event Manager plugin*
> 
> - [PR#5514](https://github.com/OctoPrint/OctoPrint/pull/5514): Little warning labels added to any system event handlers that have either implicit or explicit `shell` support
> 
> *Healthcheck plugin*
> 
> - [PR#5514](https://github.com/OctoPrint/OctoPrint/pull/5514): New health check that marks implicit (`shell` unset) system-type event handlers as issues, and explicit (`shell=True`) handlers as warnings
> 
> **🐛 Bug fixes**
> 
> *Core*
> 
> - [#5507](https://github.com/OctoPrint/OctoPrint/issues/5507): Fix an off-by-one error in the GCODE interpreter concerning valid tool number checks for `M218` and `T` commands.
> - [#5508](https://github.com/OctoPrint/OctoPrint/issues/5508): Fix a confirmed XSS vector.
> - [PR#5509](https://github.com/OctoPrint/OctoPrint/issues/5509): Fix various potential XSS vectors.
> - [#5513](https://github.com/OctoPrint/OctoPrint/issues/5513): Fix missing confirmation dialog when deleting folders with contained files and folders.
> - Various minor fixes
> 
> *Serial Connector plugin*
> 
> - [PR#5512](https://github.com/OctoPrint/OctoPrint/pull/5512): Don't stick to error state after auto detection failure

You can also take a look at the [changelog on GitHub](https://github.com/OctoPrint/OctoPrint/releases/tag/2.0.3).

Please note that this will (hopefully!) be the final bugfix release for 2026, as we are now entering the "frozen zone" of the holiday season during which only fixes for full blown blockers may be pushed live.

Like every single release (and release candidate) of OctoPrint ever since early 2016 this release was made possible only
through continued financial support by people like you! 💕

**[Click here](/support-octoprint/) if you enjoy OctoPrint and want to help with its funding!**
