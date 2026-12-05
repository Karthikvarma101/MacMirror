# MacMirror

See and control one Mac from any number of other Macs, 1080p at 60 fps: on the same network
or from anywhere in the world. Everyone who controls gets their own coloured pointer with their name.

## Install on every Mac

Needs macOS 13 or later (Apple Silicon or Intel).

1. Download **MacMirror.dmg** from [Releases](../../releases/latest), open it and drag **MacMirror**
   onto **Applications**.
2. The first time, macOS says it can't check the app. Open **System Settings → Privacy & Security**,
   scroll down and click **Open Anyway** (or, in Terminal: `xattr -dr com.apple.quarantine /Applications/MacMirror.app`).
3. When asked "find devices on your local network", click **Allow**.

## Share a Mac (the host)

Open MacMirror → **Share this Mac** → turn the switch on. A 6-digit code appears.

* **Screen Recording**: allow it the first time (System Settings → Privacy & Security → Screen &
  System Audio Recording → MacMirror). Then quit and reopen MacMirror once.
* **Accessibility** (only if viewers may control it): System Settings → Privacy & Security →
  Accessibility → MacMirror on.
* Closing the window keeps sharing; the menu-bar icon shows who is connected and stops sharing.
* "New code" changes the code (people already connected stay connected).

## View / control from another Mac

Open MacMirror → **Connect to a Mac** → pick the Mac in the list (or type its address) → type
its code → **Connect**. The code is remembered.

## From anywhere (over the internet)

On the host, **Reachable from anywhere** is on by default. The Share tab shows its
**MacMirror ID** (9 digits, it never changes) and a green "online" dot.

On any Mac, anywhere: **Connect to a Mac** → type the **MacMirror ID** in the address field →
type the code → **Connect**. Macs you reached this way are listed under "Recent, over the internet".

* It works behind any home router, mobile hotspot or office network, with nothing to set up.
  The two Macs first meet through the MacMirror relay (a small Cloudflare service). The relay only
  passes the connection along: it is encrypted end to end with the code, so the relay can't see
  the screen, the typing or the code.
* Then they try to **connect directly** (UDP "hole punching" through both routers). That usually
  works on home networks. The stats line then shows **Internet (direct)**, and the delay is
  just the distance between the two Macs. If one of the networks doesn't allow it (some mobile and
  office networks), the Macs stay on the relay ("Internet (relay)"), which adds roughly
  50 ms each way between two Macs in India. If a direct link drops, the stream falls back to the
  relay by itself and tries direct again.
* The direct link has its own encryption (a fresh key for every connection, swapped over the
  encrypted relay link) and its own recovery for lost packets, so clicks and keys always arrive, in order.
* Wi-Fi adds delay spikes, so a host on an Ethernet cable is smoother. Lower the quality
  (toolbar) if the other Mac's internet is slow; it also adapts by itself.
* Turn **Reachable from anywhere** off to allow only Macs on the same network.

* Toolbar: **View / Control**, quality (720p … Native, 30/60/120 fps), stats, full screen.
* While controlling, *all* keys go to the other Mac, ⌘-shortcuts too. Shortcuts that stay on this Mac:
  * ⌃⌥⌘C: switch View/Control
  * ⌃⌥⌘F: full screen
  * ⌃⌥⌘S: stats

  macOS itself keeps ⌘-Tab, ⌘-Space and Mission Control.
* The stats line shows the real delay from the other Mac's screen to yours, the frame rate,
  the bitrate and the network type (Wi-Fi / Ethernet / Thunderbolt).

## Several people at once

* Each viewer's pointer moves on its own and is drawn in its colour, with its name, on the host
  and on every other viewer's screen.
* Clicks, drags and scrolls happen at *your* pointer. The Mac's one real cursor follows whoever
  is moving it right now, so hover effects, tooltips and menus work. When someone else clicks,
  the real cursor jumps to their pointer for that click.
* A Mac has one keyboard focus: everyone's typing goes to the window that is in front.
  Each person's Shift, ⌘ and other modifier keys stay their own.
* A Mac has one mouse button state. While one person holds the button (a drag), other people's
  clicks wait and land the moment they let go. Two people clicking at the same instant both
  get their click.
* All viewers asking for the same quality share one hardware encoder, so 1 or 10 viewers cost
  the host the same. Every viewer has its own flow control. If one viewer's network stalls,
  only that viewer skips ahead to the next full picture. If it keeps stalling, it gets an
  encoder of its own that lowers its bitrate.

## For the lowest delay

* **Best:** connect the two Macs with a Thunderbolt / USB-C cable. They show up in the list
  over "Thunderbolt Bridge", which is near-zero network delay.
* **Next best:** Ethernet, or both Macs on the same 5 GHz / 6 GHz Wi-Fi close to the router.
* Watch in **full screen** (⌃⌥⌘F or the toolbar button). macOS then shows the picture directly
  instead of drawing it into a window. That halves the display delay: about 14 ms from the
  other Mac's frame to your screen, instead of about 30 ms in a window, in tests on one Mac.
* Leave "Lowest delay" on (Connect tab). It shows frames without waiting for the screen refresh.

## Security

* From anywhere, a viewer needs the MacMirror ID and the 6-digit code. After 10 wrong codes in a
  minute the host refuses new connections for 1 minute, then 2, 4, 8 … up to 60 minutes if it
  keeps happening. The relay also slows down repeated attempts. Use **New code** if a code was shared
  too widely.
* Only the Mac that first used a MacMirror ID can be reached under it: the relay knows it by a
  secret kept on that Mac.

The connection is encrypted (TLS 1.2, ECDHE-PSK, ChaCha20-Poly1305). The key comes from the
6-digit code, so only Macs that know the code can connect. Someone recording the network can't
test codes offline.
