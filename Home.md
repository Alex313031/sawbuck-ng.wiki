# Welcome to the Sawbuck wiki!

**Sawbuck** is a log viewer and ETW controller for Windows Chromium, Electron, and anything
else that logs through Chromium's [`//base/logging`](https://source.chromium.org/chromium/chromium/src/+/main:base/logging.h)
library.

Chromium's logging is wired into Event Tracing for Windows, which lets a controller like
Sawbuck **change log verbosity at runtime** — no restart, no rebuild — and **capture the call
stack at each logging site**, resolved and displayed alongside the message. That combination is
what makes it worth reaching for over a plain log file, and it is especially useful for code
you cannot easily attach a debugger to.

**Sawbuck-ng** is a maintained fork of the abandoned [google/sawbuck](https://github.com/google/sawbuck).
Upstream went quiet in 2014 and its released binaries stopped working with recent Chromium, so
this fork exists to get it building and working again.

## Status

- Builds and runs with **Visual Studio 2022**, 32-bit.
- Verified capturing logs from **Chromium M156**.
- Dependencies sync with a standard `gclient sync`.

In progress: 64-bit support, Windows XP support, and updating the vendored Chromium
`base`/`build` snapshot.

## Building

**The [HowToBuild](HowToBuild) page on this wiki is obsolete** — it describes an SVN checkout
from `sawbuck.googlecode.com` using Visual Studio 2005 or 2008, none of which exists any more.

Current instructions live in the repository. In short: install
[depot_tools](https://commondatastorage.googleapis.com/chrome-infra-docs/flat/depot_tools/docs/html/depot_tools_tutorial.html),
clone the repo, create a `.gclient` beside it naming the checkout directory, and run
`gclient sync` — which fetches the dependencies, applies the patches in `patches/`, and
generates the Visual Studio projects in one step.

## Using Sawbuck

| Page | |
|---|---|
| [HowToCaptureLogsOffline](HowToCaptureLogsOffline) | Capture ETW logs to a file with `logman.exe` for later viewing in Sawbuck — handy on machines where you cannot run the viewer itself. Still accurate. |
| [DebuggingTips](DebuggingTips) | Short gotchas. The most useful one: the provider list is populated by the MSI installer, so a from-source build shows no providers until they are registered. |
| [Sawdust](Sawdust) | *Sawdust*, the companion background ETW collector — a tray app that gathers logs in the wild and uploads them for later analysis in Sawbuck. Shipped separately, and not currently built by this fork. |
| [ProjectHome](ProjectHome) | The original Google Code project page, kept for reference. Includes the snippet for adding ETW logging to your own code. Most of its links are dead. |

## Contributing

[HowToContribute](HowToContribute) describes the original Chromium-style review process via
the `sawbuck-dev` group and Rietveld, both long gone. Use GitHub issues and pull requests on
[Alex313031/sawbuck-ng](https://github.com/Alex313031/sawbuck-ng) instead. The page is still
worth a skim for the code conventions, which the tree follows.

## Historical pages

These came along when this wiki was shared with the **Syzygy** project, which split off and is
itself now archived. They document Syzygy, not Sawbuck, and no Syzygy code remains in this
repository — it was removed upstream before the fork. Kept for reference only.

- [SyzygyDesign](SyzygyDesign) — Syzygy toolchain design, by far the longest document here
- [SyzygyDevelopmentGuide](SyzygyDevelopmentGuide) — Syzygy development process
- [SyzyASanDesignDocument](SyzyASanDesignDocument) — SyzyASan, the ASan-style instrumentation
- [SyzyProf](SyzyProf) — the Syzygy profiler
- [PythonBuild](PythonBuild) — the old virtualenv/egg Python build, marked deprecated on the page itself

Three pages are deprecation stubs whose replacements lived on Syzygy's Google Code wiki and are
no longer reachable: [PdbFileFormat](PdbFileFormat), [SyzyASanBug](SyzyASanBug), and
[SyzyASanHowTo](SyzyASanHowTo). [OhloSawbuckInformation](OhloSawbuckInformation) is a page of
Ohloh widget embeds that no longer render.

---

A note on links: these pages were written between 2010 and 2015, and many point at
`code.google.com`, `sawbuck.googlecode.com`, or `src.chromium.org/viewvc` — all shut down.
Where a page is still useful its content holds up even though its links do not.
