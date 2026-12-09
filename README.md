<p align="center">
  <a href="https://daeese.me">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
      <img src="assets/header-light.svg" alt="daeese, Developer yes? :p" width="900" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://daeese.me">daeese.me</a>
  &nbsp;·&nbsp;
  <a href="https://apps.daeese.me">apps.daeese.me</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/nunreasonable">@nunreasonable</a>
</p>

<p align="center"><img src="assets/divider.svg" alt="" width="900" /></p>

```
daeese; daeeseD; nunreasonable; wtv
```

### About

Won't really say much except:

- Fullstack developer
- I work with Rust, C#, JS, HTML & CSS, plus Luau for Roblox and C++ / Qt for ii on Windows

### Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=cs,dotnet,lua,cpp,qt,rust,tauri,js,html,css,linux,git" alt="tech stack" />
</p>

<p align="center"><img src="assets/divider.svg" alt="" width="900" /></p>

### Projects

<a href="https://apps.daeese.me/illogicalwindows/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ii-windows-dark.svg" />
    <img src="assets/ii-windows-light.svg" alt="ii on Windows: end-4's illogical-impulse running natively on Windows 10 and 11" width="860" />
  </picture>
</a>

#### [Illogical Windows](https://github.com/nunreasonable/ii-windows)

end-4's [illogical-impulse](https://github.com/end-4/dots-hyprland) Quickshell desktop, ported from Hyprland to run natively on Windows 10 and 11, through a Quickshell fork with a native Windows backend (C++, Qt 6 / QML, Direct3D 11, WinRT). Spotlight search, optional dwindle tiling, `Win`+drag, the Settings app, screen recording, live video wallpapers and Material You colors from your wallpaper, in eleven looks: ii, pctrade's [end4-pC](https://github.com/pctrade/end4-pC), [NabyScape](https://github.com/BillyNabil/nabyscape), [SekaiPop](https://github.com/Blapples/SekaiPop) and seven of my own. The GUI setup is Rust / Tauri and installs per user, no admin rights needed.

**26.2.0.0 “Moonwalking Radiator” is stable**. It adds seven visual styles — Mainel, Tinta, Caractere, Riso, Quadrinho, Aquário and Aparelho — and switching styles now remembers what you changed in each one. With the end4-pC layout, Settings becomes pctrade's card dashboard. Also new: an opt-in Claude Code panel that lists and resumes your sessions (inspired by lukpednoi's [Anserin](https://github.com/lukpednoi/Anserin)), a welcome screen, a big date clock and Quote and Greeting widgets, plus fixes for paths with accents and music recognition. Native ARM64 remains experimental (Windows 11 24H2 build 26100.2605+). It is still unsigned, so Microsoft Defender may flag or remove a new build; the setup shows how to add exclusions.

[Release notes and downloads](https://github.com/nunreasonable/ii-windows/releases/tag/v26.2.0.0)

<sub>[showcase](https://apps.daeese.me/illogicalwindows/) · [stable setup](https://github.com/nunreasonable/ii-windows/releases/tag/v26.2.0.0) · [quickshell fork](https://github.com/nunreasonable/quickshell/tree/windows) · [ii fork](https://github.com/nunreasonable/dots-hyprland/tree/ii-windows)</sub>

<br/>

<a href="https://apps.daeese.me/sollarety/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/sollarety-dark.svg" />
    <img src="assets/sollarety-light.svg" alt="Sollarety: a Discord bot for community servers" width="860" />
  </picture>
</a>

#### [Sollarety](https://apps.daeese.me/sollarety/)

Discord bot for community servers: moderation with a warning history, Roblox verification through Roblox's official sign-in, music from YouTube, SoundCloud or Spotify, tickets, levels and a pile of fun commands. Moderation follows your server's own Discord permissions, and it never reads your messages — it doesn't request the Message Content intent at all. Rewritten in November 2026 from C# / .NET to Rust (poise, serenity and songbird), like ccore before it.

<sub>[site](https://apps.daeese.me/sollarety/) · [add to a server](https://apps.daeese.me/sollarety/invite/)</sub>

<br/>

<a href="https://apps.daeese.me/ginrose/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ginrose-dark.svg" />
    <img src="assets/ginrose-light.svg" alt="Ginrose: a Roblox launcher for Linux, built around Rosemary" width="860" />
  </picture>
</a>

#### [Ginrose](https://github.com/nunreasonable/ginrose)

Open-source community launcher that runs the official macOS Roblox client on Linux through [Rosemary](https://github.com/microlift/rosemary), a macOS compatibility layer. It downloads the client straight from Roblox and keeps it up to date, lifts the frame-rate cap, offers FastFlags from Roblox's allowlist and per-game profiles, checks the machine for things that get in the way, shows what you're playing on Discord and, if you turn it on, where the server you joined is. The client itself is never modified. Rust with GTK 4 / libadwaita, GPL-3.0+; experimental and only tested on one setup.

**26.1.1.0** is current. The launcher has a new look and tabs by subject (Play, Graphics, Game, Integrations, System), picks the GPU that runs Roblox on machines with more than one, and adds switches to keep the game on the performance cores, for faster shader math and for symbol keys that follow the keyboard layout. It now ships [ginrose-rosemary](https://github.com/nunreasonable/ginrose-rosemary), its own Rosemary fork: upstream's newest work plus fixes for frame pacing, lost key presses and mouse input, with a dev build to try fixes before a release. Runs on Linux, FreeBSD and GhostBSD, as a Flatpak with a one-line installer, Debian, Arch and RPM packages (Fedora and openSUSE), FreeBSD builds, a Nix flake and a Gentoo ebuild, plus untested aarch64 builds.

<sub>[site](https://apps.daeese.me/ginrose/) · [download](https://apps.daeese.me/ginrose/#download) · [common problems](https://apps.daeese.me/ginrose/troubleshooting/) · [releases](https://github.com/nunreasonable/ginrose/releases/latest) · [source](https://github.com/nunreasonable/ginrose)</sub>

<br/>

<a href="https://apps.daeese.me/ginrose-studio/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ginrose-studio-dark.svg" />
    <img src="assets/ginrose-studio-light.svg" alt="Ginrose Studio: a Roblox Studio launcher for Linux, built around Rosemary" width="860" />
  </picture>
</a>

#### [Ginrose Studio](https://apps.daeese.me/ginrose-studio/)

The same idea for Roblox Studio: runs the official macOS Roblox Studio on Linux through Rosemary, built from Ginrose's code as a second program with its own app ID, folders and prefix. It's a development tool, so it leaves you in charge: any FastFlag, any environment variable or Rosemary build, a Repair button that downloads Studio again, and "Edit in Studio" links and Studio's browser login come back to the running Studio. Logging in, opening places, Team Create and dragging models work; some tools may still misbehave.

**26.1.1.0** is current, Linux only, as a Flatpak with a one-line installer, Debian, Arch and RPM packages, a Nix flake and a Gentoo ebuild. Studio gets tabs and Ginrose's new look, a GPU choice, a launch wrapper (for `gamescope` or `prime-run`), Ginrose's new switches and the same ginrose-rosemary, with frames one refresh apart and no more lost keys between frames. Control acts as Command in every shortcut by default.

<sub>[site](https://apps.daeese.me/ginrose-studio/) · [download](https://apps.daeese.me/ginrose-studio/#download) · [common problems](https://apps.daeese.me/ginrose-studio/troubleshooting/) · [releases](https://github.com/nunreasonable/ginrose/releases/tag/studio-v26.1.1.0) · [source](https://github.com/nunreasonable/ginrose)</sub>

<br/>

<a href="https://github.com/nunreasonable/quickshell-windows">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/quickshell-windows-dark.svg" />
    <img src="assets/quickshell-windows-light.svg" alt="quickshell-windows: Quickshell running natively on Windows 11 and 10" width="860" />
  </picture>
</a>

#### [quickshell-windows](https://github.com/nunreasonable/quickshell-windows)

[Quickshell](https://quickshell.outfoxxed.me), the QtQuick toolkit for building desktop shells, running natively on Windows 11 and 10: a Windows backend for the engine, QML stand-ins for the Linux-only modules, and a one-command install that needs no admin rights. Most of Quickshell's API is backed by Windows itself — app bars that reserve screen space, global hotkeys, virtual desktops as workspaces, media, audio, tray and notifications — so configs written for Linux need few changes. It's the engine under Illogical Windows, without the shell on top. Unofficial port, LGPL-3.0.

<sub>[releases](https://github.com/nunreasonable/quickshell-windows/releases/latest) · [how the port works](https://github.com/nunreasonable/quickshell-windows/blob/main/WINDOWS.md) · [quickshell fork](https://github.com/nunreasonable/quickshell/tree/windows)</sub>

<br/>

<a href="https://www.roblox.com/communities/17047605/Imperial-Engineer-Corps#!/about">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/blood-oath-dark.svg" />
    <img src="assets/blood-oath-light.svg" alt="Blood Oath: Brazil 1898, an open-world Roblox game set in the sertão" width="860" />
  </picture>
</a>

#### [Blood Oath: Brazil 1898](https://www.roblox.com/communities/17047605/Imperial-Engineer-Corps#!/about)

Open-world Roblox game in Luau, set in the sertão of northeastern Brazil in 1898, the age of the cangaço. Pick a side between four factions — cangaceiros, the Volante police, jagunços and sertanejos — and build up fame, bounties and a story told in chapters, with player-founded gangs and volantes. In development by my group, the Imperial Engineer Corps.

<sub>[group](https://www.roblox.com/communities/17047605/Imperial-Engineer-Corps#!/about) · [discord](https://discord.com/invite/fdD6Mc6CAw)</sub>

<br/>

<a href="https://ccore.daeese.me/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ccore-dark.svg" />
    <img src="assets/ccore-light.svg" alt="ccore: administration bot for the 12° Regimento de Infantaria &quot;Chaves&quot;" width="860" />
  </picture>
</a>

#### [ccore](https://github.com/nunreasonable/cornwall-discord-application)

The project Sollarety's infrastructure came from. Administration bot in Rust (rewritten from C# / .NET in November 2026) for the 12° Regimento de Infantaria "Chaves" in CONSTANTES: enlistment with automatic Roblox verification, deployments, a battle audit kept in sync with the regiment's spreadsheet, and promotions by rank. Its staff dashboard signs in with Discord and gives each officer what their rank allows. Mass DMs end in a report of who got them and why the rest didn't, members can opt out of them, and a regimental blacklist keeps chosen Roblox accounts from enlisting. Server-locked on purpose. ccore for the 12° won't get as many updates from now on (it isn't disabled): it was the kickstart that let Sollarety shine. In the near future it may be rebranded into an "engine", my own Discord bot / app template for building any app.

<sub>[site](https://ccore.daeese.me/) · [status](https://ccore.daeese.me/status/) · [terms](https://ccore.daeese.me/termsofservice/) · [privacy](https://ccore.daeese.me/privacypolicy/)</sub>

<br/>

<a href="https://github.com/nunreasonable/rosemary-gentoo-overlay">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/gentoo-overlays-dark.svg" />
    <img src="assets/gentoo-overlays-light.svg" alt="Gentoo overlays: Portage ebuilds for Rosemary, Ginrose and Mocktail" width="860" />
  </picture>
</a>

#### [Gentoo overlays](https://github.com/nunreasonable/rosemary-gentoo-overlay)

Two unofficial Portage overlays, so Gentoo users can `emerge` these. [rosemary-gentoo-overlay](https://github.com/nunreasonable/rosemary-gentoo-overlay) builds [Rosemary](https://github.com/microlift/rosemary), the macOS compatibility layer behind Ginrose, from source as `app-emulation/rosemary` (0.4.1, an offline Cargo build), Ginrose's fork as `app-emulation/ginrose-rosemary`, and `games-util/ginrose` for Ginrose and Ginrose Studio (26.1.1.0). [mocktail-gentoo-overlay](https://github.com/nunreasonable/mocktail-gentoo-overlay/tree/gentoo-overlay) has ebuilds for [Mocktail](https://github.com/komaruworld/mocktail), the compatibility runtime that runs the Android x86-64 Roblox client on Linux: `app-emulation/mocktail` (source build plus a live `-9999`) and `app-emulation/mocktail-bin` as a prebuilt fallback.

<sub>[rosemary overlay](https://github.com/nunreasonable/rosemary-gentoo-overlay) · [mocktail overlay](https://github.com/nunreasonable/mocktail-gentoo-overlay/tree/gentoo-overlay) · Rosemary and Mocktail are packaged, not mine; Ginrose is</sub>

<br/>

<a href="https://github.com/nunreasonable/end4-daeese">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/end4-daeese-dark.svg" />
    <img src="assets/end4-daeese-light.svg" alt="end4-daeese: a personal Hyprland and Quickshell setup" width="860" />
  </picture>
</a>

#### [end4-daeese](https://github.com/nunreasonable/end4-daeese)

My personal Hyprland + Quickshell setup: pctrade's [end4-pC](https://github.com/pctrade/end4-pC), itself based on end-4's [illogical-impulse](https://github.com/end-4/dots-hyprland), with my own changes on top — an optional red-and-black cyberdeck mode, a wallpaper per workspace, welcome screens — and the rest of my dotfiles next to it. Tuned for one machine and changed whenever I feel like it. **No support, use at your own risk.**

<sub>[repo](https://github.com/nunreasonable/end4-daeese) · [end4-pC](https://github.com/pctrade/end4-pC) · [illogical-impulse](https://github.com/end-4/dots-hyprland)</sub>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/gdsm-dark.svg" />
  <img src="assets/gdsm-light.svg" alt="GDSM: All Men. All Time." width="860" />
</picture>

#### GDSM

All Men. All Time.

<br/>

> More at **[daeese.me](https://daeese.me)** and **[apps.daeese.me](https://apps.daeese.me)**

<p align="center"><img src="assets/divider.svg" alt="" width="900" /></p>

### Elsewhere

<p>
  <a href="https://daeese.me"><img src="https://img.shields.io/badge/website-daeese.me-000000?style=for-the-badge&logo=safari&logoColor=white" alt="website" /></a>
  <a href="https://apps.daeese.me"><img src="https://img.shields.io/badge/apps-apps.daeese.me-ff2d62?style=for-the-badge&logo=safari&logoColor=white" alt="apps" /></a>
  <a href="https://discord.com/users/1402344358199689348"><img src="https://img.shields.io/badge/discord-@daeese-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="discord" /></a>
</p>

### Now playing

<p>
  <a href="https://discord.com/users/1402344358199689348">
    <img src="https://lanyard.kyrie25.dev/api/1402344358199689348?showBanner=animated&waveColor=transparent&waveSpotifyColor=transparent&bannerFilter=brightness(0.6)&hideDiscrim=true&idleMessage=nothing%20running%20right%20now" alt="discord presence via lanyard" />
  </a>
  <br/>
  <sub>live version on <a href="https://daeese.me">daeese.me</a></sub>
</p>

### Downloads

<p align="center">
  <img src="assets/downloads.gif" alt="Total release asset downloads across all public repositories" />
  <br/>
  <sub>Release file downloads across all my public repositories · refreshed every 6 hours</sub>
  <br/>
  <sub>Counts each file download, including pre-releases; excludes source ZIPs and clones. <a href="assets/downloads.json">Breakdown by repository</a> · artwork via <a href="https://github.com/journey-ad/Moe-Counter">Moe Counter</a></sub>
</p>

### Stats

<p>
  <img src="https://github-stats-extended.vercel.app/api?username=nunreasonable&show_icons=true&hide_border=true&theme=transparent&hide_title=true" alt="github stats" height="150" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=nunreasonable&layout=compact&hide_border=true&theme=transparent&hide_title=true&langs_count=8" alt="top languages" height="150" />
</p>

<p align="center"><sub>online now — @daeese · @nunreasonable</sub></p>
