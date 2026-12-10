# ❄︎ Snowgody ❄︎

A little snowfall for your desktop, on Mac, Windows and Linux ☃️

Snow drifts down and settles on your windows, the Dock and the taskbar. Roll it into snowballs, stack them into a snowman, and hang some fairy lights while you're at it.

The Mac app is called **Snowgody**. The Windows and Linux versions still go by their old name, **WinterIsComing**.

<!-- ![demo](docs/demo.gif) -->

## 🎁 Download

| | |
|---|---|
| **Mac** | [Latest Mac release](https://github.com/ylbergalica/WINTER_IS_COMING/releases/latest) · download the `-mac-` zip, unzip, move the app to Applications, open it |
| **Windows** (beta) | [WinterIsComing-windows-v0.1-beta.zip](https://github.com/yike-shi/WINTER_IS_COMING/releases/tag/windows-v0.1) · unzip, open `WinterIsComing.exe` |
| **Linux** (beta) | runs from the code, see [Linux version](#-linux-version-beta) below |

On the release page, grab the zip with the app's name and `mac` or `windows` in it (not the "Source code" ones).

**The first time you open it**, your computer may stop it, because the app isn't signed with a paid developer account yet:

- **Mac**: click **Done**, then go to **System Settings → Privacy & Security** and click **Open Anyway**. Just once, and you're all set.
- **Windows**: click **More info → Run anyway**.

Don't worry, the app never connects to the internet, and all of its code is right here 💙

## ✨ What you can do

- **Watch it snow**: flakes drift down in three soft layers and pile up on your windows
- **Drag a window**: the snow on top slides right off
- **Roll a snowball**: move your mouse sideways over the snow, no clicking needed
- **Push it**: roll one snowball into another and give it a nudge
- **Carry it**: hold the left mouse button on a snowball and take it anywhere
- **Build a snowman**: stack three snowballs, and he gets a carrot nose and a red scarf ⛄
- **Hang fairy lights**: turn them on and watch them swing into place
- **Listen to Christmas music** (Mac): an upbeat medley of Jingle Bells, Deck the Halls and We Wish You a Merry Christmas, with sleigh bells and chimes. It changes key every time through
- **Send a gift** (Mac): pick a teammate under **❄︎ → Send a Gift To**, choose a present, the wrapping paper and a note, and Santa's sleigh flies across their screen and drops it by parachute. They click it to open it and can send a thank-you back, which Rudolph delivers. Pick **Yourself** to preview it
- **Be a Secret Santa** (Mac): tick it when sending a gift and your name stays secret until Christmas Day, when a sleigh flies by to reveal who it was
- **Send a sleigh message** (Mac): **❄︎ → Sleigh Message to Everyone** flies your message across every teammate's screen on a banner behind Santa's sleigh
- **Pick a mood** (Mac): **🎄 Full Christmas** turns everything on, **☕️ Cozy & Quiet** keeps the snow and lights but drops the music and frost, and **💼 Work Mode** lets the snow just fall, with nothing piling up, no music and no snowballs from teammates (gifts still arrive). Single switches live under **❄︎ → Customize**

Everything else lives in the ❄︎ menu: in the menu bar on Mac, in the system tray on Windows (click **^** if you don't see it). On Mac it's sorted into a few groups: moods at the top, then pause and snow amount, then gifts and sleigh messages, with **Team Fun**, **Play** and **Customize** for the rest.

## 🧰 Snow falling behind the Dock?

To put snow, snowballs and gifts on top of the Dock, the Mac app needs to know where the Dock is, and macOS only tells apps that have **Accessibility** permission. Until it has it, Snowgody guesses, so things can sit a little past the Dock's ends.

When the permission is missing, Snowgody opens a small helper at startup, and a **⚠️ Snow Falling Behind the Dock? Fix It…** line sits at the top of the ❄︎ menu. Click **Turn It On**, then:

1. In the list that opens, switch on **Snowgody**. It's under **System Settings → Privacy & Security → Accessibility**, which newer macOS calls **Device Control and Data Access**.
2. Not in the list? Click **+** and choose **Applications → Snowgody**.
3. Already switched on, or listed as **WinterIsComing** (the app's old name)? macOS has forgotten it. Select it, click **–**, then add Snowgody again with **+**.

The helper turns green and a little confetti goes off on your Dock the moment it works. Snowgody only reads where the Dock is and how big it is.

## 🛠️ Build it yourself

**Mac** (needs `swiftc`; run `xcode-select --install` if you don't have it)

```sh
git clone https://github.com/ylbergalica/WINTER_IS_COMING.git
cd WINTER_IS_COMING
zsh build.sh            # run it
zsh make_app.sh 1.3     # or package it as dist/Snowgody.app plus a zip for a release
```

**Windows** (needs the [.NET 8 SDK](https://dotnet.microsoft.com/download))

```sh
cd WINTER_IS_COMING/windows
dotnet run -c Release
```

## 🐧 Linux version (beta)

Snow falls on your desktop and piles up on your windows and along the bottom of the screen, and dragging a window still sends it sliding off. Snowballs, snowmen and fairy lights aren't here yet.

It works best on **X11**. On Wayland the snow still falls, but it can't see your windows, so it won't pile up on them.

**1. Install what it needs**

```sh
# Ubuntu / Debian
sudo apt install python3 python3-gi python3-gi-cairo gir1.2-gtk-3.0 python3-xlib

# Fedora
sudo dnf install python3 python3-gobject python3-cairo gtk3 python3-xlib

# Arch
sudo pacman -S python gtk3 python-gobject python-cairo python-xlib
```

**2. Run it** from the project folder

```sh
python3 linux/winter_snow/main.py --snow medium
```

There's no tray icon on Linux. Instead, a small control window lets you pause, change the amount of snow, clear it or quit, and so do the keys `p`, `1` `2` `3`, `c` and `q`.

Something looks off? `python3 linux/winter_snow/main.py --diagnose` checks your setup without opening a window.

The Linux version was made by [@YuvrajVerma09arch](https://github.com/YuvrajVerma09arch) in [#12](https://github.com/yike-shi/WINTER_IS_COMING/pull/12). Thank you for bringing the snow to Linux 🐧💙

## 🎨 Make it yours

Every setting lives at the top of `WinterIsComing.swift` and `windows/Program.cs`: how much snow falls, how fast, how big a snowball can grow. Change a number and run it again.

## 💙 License

[MIT](LICENSE) · Made with 💙 and a little help from Claude
