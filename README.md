<p align="center">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/banner.png">
  <img src="docs/assets/banner.webp" width="100%" alt="Blood Bar. A drop falls onto black glass, spreads into a pool, and the name stands up out of it in wet red letters.">
</picture>
</p>

<h1 align="center">🩸 Blood Bar · 液态任务栏中文增强版</h1>

**[下载中文版 bloodbar.exe](https://github.com/yaoiyiXu/blood-bar-zh/releases/latest/download/bloodbar.exe)** · [发行说明和校验值](https://github.com/yaoiyiXu/blood-bar-zh/releases/latest)

本版基于上游 0.3.8。在开始菜单输入「深色模式」「任务栏」可查找设置，输入「5分钟」或「倒计时10」可启动计时器。剪贴板支持分类和预览，天气默认关闭，开启后会向 Open-Meteo 查询所选地点的天气。

在 **设置 → 动画与字体** 开启「显示音乐动态波形」，可选择封面、柱状或液态样式。主屏的柱状模式保留 48 根音量柱，可选择系统输出、麦克风或混合。混合模式显示两路较高的峰值。灵敏度可选自动、1 倍、2 倍或 4 倍，仅影响显示。麦克风模式无需播放音乐，只读取设备电平，不保存音频。也可单独开启「在扬声器旁显示麦克风」。

本版也修复了使用专辑封面配色时拉丝根部的颜色断层。除下方构建测试外，可在项目根目录用 Python 3 运行 `python tools/test_album_tint.py` 检查颜色过渡。

首次启动时，在配置向导第一页的 **Language / 语言** 中选择 **简体中文**。使用中可右击任务栏空白处，依次选择 **Settings → Appearance → Language / 语言**。切换立即生效，下次启动时保留。切回英文请打开 **设置 → 外观 → 语言 → English**。

此分支汉化了配置向导、设置页、任务栏菜单、快捷设置、资源和用量面板、开始菜单搜索、剪贴板、天气及计时器。部分动态提示和其他面板仍使用英文。下方原作者的下载链接指向上游英文版。从本分支构建请参阅 [Build it](#build-it)。翻译和测试分别见 [language.blood](src/settings/language.blood) 与 [language_tests.blood](tests/language_tests.blood)。

**Blood Bar is a taskbar for Windows 11 made of liquid blood.** It sticks to your pointer, stretches, and snaps back. It opens up when a message comes, and melts shut again.
Use it beside the Windows taskbar, or in its place. Not a fan of blood? Make it clear glass.

One file of 2.7 MB. Free, open source, and it only goes online if you switch the weather on.

[Get it](#get-it) · [What it does](#what-it-does) · [Make it yours](#make-it-yours) · [Your taskbar comes back](#your-taskbar-comes-back) · [Local only](#local-only) · [Numbers](#numbers) · [Build it](#build-it) · [Not done yet](#not-done-yet) · [Credits](#credits)

<img src="docs/assets/stretch.webp" width="100%" alt="The pointer pulls a strand of blood out of the bar until it snaps back.">

<h2 id="get-it"><img src="docs/assets/get.webp" width="100%" alt="Get it"></h2>

**[Download bloodbar.exe](https://github.com/tuancookiez-hub/blood-bar/releases/latest/download/bloodbar.exe)**, then try it first. In a terminal, where you saved it:

```
.\bloodbar.exe --try        beside the Windows taskbar, no keys taken
.\bloodbar.exe              the real thing: an onboarding asks what it may take over
.\bloodbar.exe --install    copies it to your programs, with an entry in Start
.\bloodbar.exe --quit       ends it
```

A double-click works too. No administrator is needed, and nothing is replaced until you switch it on.

**Windows may warn you** about an unknown publisher, because the file is not signed: *More info*, then *Run anyway*. To check that you have the right file, compare
`Get-FileHash .\bloodbar.exe` with the checksum on the [release page](https://github.com/tuancookiez-hub/blood-bar/releases/latest).

To remove it, use *Installed apps* in Windows, or `bloodbar --uninstall`.

<h2 id="what-it-does"><img src="docs/assets/does.webp" width="100%" alt="What it does"></h2>

| | |
|---|---|
| <img src="docs/assets/message.webp" width="100%" alt="A message parts the islands of the bar."><br>**Messages part the bar.** Blood fills the gap. To quiet an app, right-click its message in the clock's panel. | <img src="docs/assets/quick.webp" width="100%" alt="Quick settings, with a volume slider that fills with blood."><br>**Quick settings, filled with blood.** Volume, brightness, dark mode, power, Wi-Fi and Bluetooth. |
| <img src="docs/assets/start.webp" width="100%" alt="Start finds a program and works out 15% of 80."><br>**Start finds and counts.** What you use most comes first: programs, settings, files, `15% of 80`, `timer 10`. | <img src="docs/assets/clips.webp" width="100%" alt="The clipboard history, opened from Start and searched."><br>**A clipboard that remembers.** Search what you copied. Off until you want it. |

**Need a window somewhere else? Just pull it out.** Pull an icon up out of the bar, or a window out of its preview or Alt+Tab. Pick a layout at the top of the screen, then click
what goes in the part that is still empty.

<img src="docs/assets/pull.webp" width="100%" alt="A window is pulled out of its icon on a neck of blood, bursts free, and lands in a layout. The empty part offers the other windows.">

- **Icons tell you:** the count or dot a program puts on its taskbar icon, and an orange light when it wants attention.
- **Alt+Tab** with live windows. Type to filter, `Delete` closes.
- **All windows** at once, open until you are done sorting: `Win+Alt+Tab`. `Win+Tab` and its desktops stay with Windows.
- **Your day:** calendar, the weather if you want it, your own appointments and `.ics` files, reminders, to-dos and timers.
- **Music:** the song, its place in time, the volume of its player, and of every other program. If you like, a wave that moves with it, on the cover, as bars along the edge, or as the blood of the island itself.
- **Your PC:** disks, memory, processor, and the programs that use the most.
- **Limits of Claude and Codex,** or any others from a `limits.json` of your own.
- **Every screen,** at the top or the bottom, hiding by itself if you like. It steps aside for games and full-screen films.
- **Keyboard and screen readers:** `Win+B` puts the keyboard on the bar, once you let it take that key, and everything on it has a name.
- **Starts with Windows** if you like, and is there soon after you sign in.

The features, and which of them were tried: [FEATURES.md](FEATURES.md).

<h2 id="make-it-yours"><img src="docs/assets/yours.webp" width="100%" alt="Make it yours"></h2>

Choose **English** or **简体中文** on the first onboarding page or in **Settings → Appearance → Language / 语言**. English is the default. Simplified Chinese covers onboarding, settings, taskbar menus, quick settings, system and usage panels, Start search, clipboard history, weather and timers. Other panels and some status messages remain in English.

The first start puts the bar together with you. Tick an island, and a tendril of blood runs down and forms it. Drag it into any order. To do it again, right-click the bar and choose **Onboarding**.

<img src="docs/assets/islands.webp" width="100%" alt="The onboarding: islands drain from the bar, come back one by one, and are dragged into order.">

| | |
|---|---|
| <img src="docs/assets/glass.webp" width="100%" alt="The bar turns from blood to clear glass over a sunset."><br>**Or clear glass,** over your own wallpaper. | <img src="docs/assets/picker.webp" width="100%" alt="The bar opens in its middle and shows the colour under the pointer."><br>**Any colour you like,** even one picked from your screen. |
| <img src="docs/assets/tiles.webp" width="100%" alt="The pencil opens a second panel, and tiles are dragged out and into order."><br>**Tap the pencil** and drag quick settings in, out, or into order. | **And the rest:** dark or light, four sizes, how round it is, the typeface, and how much it moves. |

<h2 id="your-taskbar-comes-back"><img src="docs/assets/back.webp" width="100%" alt="Your taskbar comes back"></h2>

- Hiding the taskbar, the Windows key, Alt+Tab and Win+Alt+Tab are **separate switches**, all off at first.
- When you hide the taskbar, you have **30 seconds** to change your mind.
- A second small process **brings it back** when Blood Bar ends or crashes.
- By hand: `bloodbar --restore`. It ends the bar and puts the taskbar back.

<h2 id="local-only"><img src="docs/assets/local.webp" width="100%" alt="Local only"></h2>

**Your things stay on your PC.** No account, no tracking, no updater. The one thing that goes online is the weather, off until you switch it on: Windows' own `curl.exe` asks open-meteo.com while the calendar is open, with nothing but the name you search for or the rough place you chose. The program itself links no network library, and a build that did would not be released. Web searches open in your
own browser, and only when you click one.

Off until you switch them on: the weather, reading notifications, login codes, clipboard history, recent files, Codex, screen time, the level of your microphone and `Win+V`.
The microphone is never opened and nothing is recorded: the bar reads only how loud it is, as one number from Windows, and that moves only while another program uses it.
If you use Claude Code, the bar reads your limits from its file on this PC.
Start shows your name and picture, which Windows keeps on this PC.
Its search puts first what you use: it reads how often Windows saw you open each program, and notes what you open from Start in `used.txt`. *What you use comes first* in the settings
switches both off and empties the file.
While Start is open it reads the names of files in your user folder, and keeps them in memory only. That can be switched off.

Its own files are in `%LOCALAPPDATA%\BloodBar`: settings, lists, your `limits.json`, and the folders `calendars` and `icons`.

There is no updater, so new versions are on the [releases page](https://github.com/tuancookiez-hub/blood-bar/releases).

<h2 id="numbers"><img src="docs/assets/numbers.webp" width="100%" alt="Numbers"></h2>

| | |
|---|---|
| Program | one file, 2.7 MB, nothing beside it |
| Processor at rest | about 1% of one core |
| While a message slides in | 20 to 30% of one core, for a second or two |

**Early numbers from one PC,** a Ryzen 5 5600X with two screens, on 26 December 2026 with version 0.2. At rest means two runs of 200 seconds with nobody at the mouse or keyboard.

<h2 id="build-it"><img src="docs/assets/build.webp" width="100%" alt="Build it"></h2>

It is written in [Blood](https://blood-lang.org), all but the shader that draws the liquid, `src/liquid/blood.hlsl`. No browser inside, no game engine, no C.

You need Windows 11, Blood 0.0.26, LLVM 21, the Visual Studio 2022 build tools and the Windows SDK. `b.ps1` holds the folders of the author's PC; change them to yours.

```powershell
git clone https://github.com/tuancookiez-hub/blood-bar
cd blood-bar
powershell -ExecutionPolicy Bypass -File b.ps1 test
powershell -ExecutionPolicy Bypass -File b.ps1 dist
.\dist\bloodbar.exe --try
```

| Where | What |
|---|---|
| `src/bar` | the bar itself: `main` runs it, then apps, badges, previews, tray and keyboard walk |
| `src/liquid` | how the blood moves and looks, and its shader |
| `src/panels` | what opens above the bar: menus, quick settings, messages, clipboard, limits |
| `src/start` | Start, search and its answers |
| `src/day` | calendar, weather, appointments, to-dos and timers |
| `src/sound` | volume and music |
| `src/arrange` | Alt+Tab, layouts, and windows pulled out of the bar |
| `src/settings` | settings, colours and the onboarding |
| `src/system` | windows and files, the keys, the guard of the taskbar, installing and starting |
| `tests` | `b.ps1 test` runs them |
| `tools` | trials with real clicks, for throwaway computers only |

<h2 id="not-done-yet"><img src="docs/assets/not-yet.webp" width="100%" alt="Not done yet"></h2>

**State: 0.3, early.** Expect rough edges.

- It is in daily use on one PC. Installing, trying, replacing the taskbar, crashing and removing it were also tried on two clean virtual machines: Windows 11 on ARM and
  Windows Server 2025.
- Wi-Fi, Bluetooth and battery are built, but untried.
- It is not signed.

Something broke? [Tell me](https://github.com/tuancookiez-hub/blood-bar/issues), with your version of Windows and how many screens you have.

<h2 id="credits"><img src="docs/assets/credits.webp" width="100%" alt="Credits"></h2>

The idea, the list of features and the layout of several panels come from [Smooth](https://github.com/fursonek/smooth) by fursonek, which is under the GPL 3.0, and so is
this. How programs send their tray icons was learned from Smooth and from [ManagedShell](https://github.com/cairoshell/ManagedShell) (Apache 2.0).
The album's colour in the pulled strand and the wave along the edge come from [yaoiyiXu](https://github.com/yaoiyiXu).
An independent project, not connected with any of them, with Microsoft or with the Blood team.

## Contributing

Bug reports, ideas and pull requests are welcome: [CONTRIBUTING.md](CONTRIBUTING.md) says how to build it and what to look out for. Found a security hole? Please tell it
[in private](SECURITY.md).

## Licence

Copyright (C) 2026 [tuancookiez-hub](https://github.com/tuancookiez-hub). Blood Bar is open source under the [GPL 3.0](LICENSE): use it, change it and sell it. If you hand out a changed version, it has to be under the GPL
too, with its source.

**Say where it comes from.** The licence asks you to keep the copyright notice in every copy, also when you take only a larger part of the code. A link to
[Blood Bar](https://github.com/tuancookiez-hub/blood-bar) where your users can see it is not required, but very welcome.

## Support

<a href="https://ko-fi.com/tuandev"><img src="https://raw.githubusercontent.com/tuancookiez-hub/.github/main/assets/kofi.png" width="640" alt="Buy me a coffee: scan the code or click to open ko-fi.com/tuandev"></a>
