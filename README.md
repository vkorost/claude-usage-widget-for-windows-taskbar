# Claude Usage Widget For Windows Taskbar — patched fork

> ### This is a fork, and it exists for exactly one reason.
>
> On a busy taskbar the widget's numbers get drawn **on top of a taskbar button's label**, so
> both are legible at once and the widget looks broken. This fork carries the one-commit fix
> for that and nothing else.
>
> The app, its design and all the credit belong to
> **[AbdoSarmini](https://github.com/AbdoSarmini)** —
> [upstream repository](https://github.com/AbdoSarmini/claude-usage-widget-for-windows-taskbar).
> The fix has been offered back as
> [pull request #14](https://github.com/AbdoSarmini/claude-usage-widget-for-windows-taskbar/pull/14).
> **If that is merged, use upstream and ignore this fork.**
>
> ### There are no download links here, on purpose.
>
> The published release still contains this bug, so a download button on a page about the fix
> would hand you the broken build. [Build it from source](#install) instead — it is one command.

See your Claude **5-hour** and **weekly** usage right on the Windows 11 taskbar, next to the clock.

<p>
  <img src="docs/screenshot-light.png" alt="Widget on a light taskbar" width="490"><br>
  <img src="docs/screenshot-dark.png" alt="Widget on a dark taskbar" width="490">
</p>

## The bug this fork fixes

The widget is a transparent, layered child window of the taskbar, parked just left of the tray.
Nothing stops Windows from laying an app button underneath it — and when it does, the button's
label shows straight through the numbers:

<img src="docs/overlap-bug.jpg" alt="A taskbar button label showing through the widget's numbers" width="620">

That is `*new 1 - Notepad++` and `5h 67%` occupying the same pixels.

It needs two things, so plenty of people will never see it: taskbar buttons carrying **labels**
(`Combine taskbar buttons` set to *Never* or *When taskbar is full*, which makes each button
roughly 150 px instead of 44 px), and enough windows open that the button row reaches the tray
end of the bar. The narrower your screen, the fewer windows it takes.

**The fix:** the widget paints the taskbar's own background colour behind itself before drawing.
Over empty taskbar that changes nothing you can see — it paints the bar's colour onto the bar.
Where a button has slid underneath, the label is hidden and the button is cleanly clipped.

<img src="docs/overlap-before-after.png" alt="Before and after the fix" width="620">

The colour is read from the screen rather than assumed, so it stays correct under light and dark
themes, accent colours and acrylic. Full reasoning, measurements and the alternatives that were
tried and rejected are in [PR #14](https://github.com/AbdoSarmini/claude-usage-widget-for-windows-taskbar/pull/14).

## Features

- Always visible in the taskbar, not hidden in the tray.
- Tiny: about 5 MB of memory and near-zero CPU.
- Turns orange above 75% and red above 95%, like Claude Code.
- Hover for reset times and details.
- Follows your light or dark Windows theme.
- Multiple Claude Code accounts at once.
- Customizable size, icon, labels and rings.
- Button labels can no longer bleed through the numbers.

## Requirements

- Windows 11.
- [Claude Code](https://code.claude.com/docs/en/setup) signed in with a Claude subscription (Pro, Max, Team or Enterprise). Run `claude` once and sign in; it doesn't need to stay open.

API keys and the Claude desktop app / claude.ai alone aren't supported.

## Install

Needs [Rust](https://rustup.rs/) (MSVC toolchain) and the Windows SDK.

```
git clone https://github.com/vkorost/claude-usage-widget-for-windows-taskbar
cd claude-usage-widget-for-windows-taskbar
cargo build --release
```

Then put `target\release\claude-usage-widget.exe` somewhere permanent, run it, and right-click
it to tick **Start with Windows**. The widget appears left of the tray icons.

> **Antivirus.** A freshly built, unsigned executable copied into a new folder and registered to
> start with Windows is also what a dropper looks like, and some security products react
> accordingly — one here quarantined the exe and reverted the autostart entry. If that happens,
> add the folder you keep it in to your antivirus's exceptions, then restore the file. Letting
> the widget tick **Start with Windows** itself is treated more leniently than a script writing
> the registry key for you.

## Updating

> **Careful: "Check for updates" points at the upstream repository, not this fork.** The repo it
> checks is compiled in. Once upstream publishes a version newer than 1.3.1, this build will
> offer that update, and installing it **replaces the patched exe with one that still has the
> overlap bug**. Until then no update is offered.
>
> To stay patched, rebuild from this fork instead. Better still, watch
> [PR #14](https://github.com/AbdoSarmini/claude-usage-widget-for-windows-taskbar/pull/14) — once
> it is merged upstream, the normal updater is the right way to get it and this fork is finished.

## Usage

<img src="docs/screenshot-menu.png" alt="The widget's right-click menu" width="377">

- **Hover** for details, **left-click** to open your usage page on claude.ai.
- **Right-click** for everything else: update interval, show remaining instead of used, customize the look, add accounts, start with Windows, check for updates and exit.

### Multiple accounts

If you run Claude Code with another config folder (e.g. `CLAUDE_CONFIG_DIR=$HOME\.claude-work`), right-click → **Accounts → Add account…** and pick that folder. Each account gets its own row.

## Troubleshooting

| Problem | Fix |
|---|---|
| Numbers dimmed, tooltip says to sign in | Run `claude` and sign in again. |
| `–` instead of numbers | Check your internet, or hover for the error. |
| `–` after restarting it many times | Rate limiting; it backs off and recovers on its own. |
| Widget overlaps app icons | Make it narrower under **Customize** (hide labels or icon, smaller font). |
| Button labels show through the numbers | Fixed in this fork — you are running an unpatched build. |
| Not on my second monitor | Only the main taskbar is supported. |

## Privacy

Your usage is read from Anthropic (`api.anthropic.com`, `platform.claude.com`), the same servers Claude Code uses. Update checks go to GitHub. Your login stays on your PC. No analytics or telemetry.

## Uninstall

Untick **Start with Windows**, click **Exit**, and delete the exe. Settings live in `HKEY_CURRENT_USER\Software\ClaudeUsageWidget`.

## Credits

Everything here is [AbdoSarmini](https://github.com/AbdoSarmini)'s work apart from a single
commit. This fork adds no features and takes none away; it exists only until the overlap fix
lands upstream.

I hit the bug and reported it with a screenshot — I did not write the fix. The investigation,
the code and the write-up were done by Claude (Claude Opus 5, in Claude Code).

## Disclaimer

Unofficial community project, not affiliated with or endorsed by Anthropic. "Claude" is a trademark of Anthropic.

## License

[MIT](LICENSE) — same as upstream.
