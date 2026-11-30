<p align="center"><img src="icons/icon128.png" width="96" height="96" alt="Hidr icon"></p>

# Hidr

> **This is the documentation repo for Hidr.** It holds the public docs, screenshots and the [privacy policy](PRIVACY.md). The extension's source code is not here. For help or bug reports, [open an issue](https://github.com/DavidAnsc/hidr/issues).

> **Hidr is a mobile extension.** It's built for browsing X on a phone, first in Safari on iPhone. It is **not** meant for general use on a desktop computer: X's regular desktop site doesn't show the swipe-up video feed, so on a laptop or desktop Hidr has nothing to do and changes nothing.

Tap a video on X on your phone and it can open a full-screen feed where swiping up plays recommended videos one after another. **Hidr stops that feed.** You still get the video you tapped. Everything else on X, including videos in your timeline, works as usual.

<p align="center">
  <img src="docs/iphone-post-video.webp" width="260" alt="Tapped video on X in Safari on iPhone, shown on its post instead of the swipe-up feed">
  <img src="docs/iphone-post-video-2.webp" width="260" alt="The same post later in the video, still no swipe-up feed">
  <img src="docs/iphone-app-plans.png" width="260" alt="Hidr app on iPhone with Safari extension status and plans">
</p>

## What it does

Open Hidr from the browser's extensions menu and choose what happens when X opens the swipe-up video feed:

- **Block scrolling** (recommended): you stay on the video you opened, but you can't swipe, scroll or arrow-key to the next one. You can still play, pause and seek, read replies, close the video, or go back.
- **Send me back to the post**: you land on the post with the video instead of the feed.

The switch at the top turns it on or off. Changes apply to open X tabs right away.

## Where it runs

| | Status | Who it's for |
|---|---|---|
| **Safari on iPhone** | Coming to the App Store | The main target. Everyday use on your phone. |
| **Chromium extension** (Chrome, Edge, Brave and other Chromium browsers) | [Available on the Chrome Web Store](https://chromewebstore.google.com/detail/hidr/lmffdidbhilioikiibdpbaphcmgbpnnm) | The same extension. Useful in mobile browsers that can run Chromium extensions, and for testing X's mobile site on a computer. |

On a desktop computer, Hidr only does something when you view X's mobile site (for example with an iPhone user agent or the browser's device emulation). On X's normal desktop site it stays idle. If you only use X on a computer, you don't need Hidr.

## Plans

Hidr needs an active plan to work: monthly or lifetime. On iPhone you buy it inside the Hidr app through the App Store. In the Chromium extension you buy it from the popup, and **Already paid? Sign in** restores a plan you already have.

## Privacy

Hidr collects nothing. No analytics, no tracking, no ads. On Safari it makes no network requests of its own; in the Chromium extension it only sends a random ID to ExtensionPay to check your plan. It only runs on x.com and twitter.com, and it stores just your two settings on your device. See [PRIVACY.md](PRIVACY.md).

## Install

### Safari (iPhone)

Coming to the App Store. After installing, go to Settings > Apps > Safari > Extensions > Hidr, turn it on, and allow it on x.com.

### Chromium

Install it from the [Chrome Web Store](https://chromewebstore.google.com/detail/hidr/lmffdidbhilioikiibdpbaphcmgbpnnm). It works in Chrome and other Chromium browsers that accept Chrome Web Store extensions (Edge, Brave, ...). Then pin it and open it from the toolbar.

To try it on a computer, open X with device emulation (DevTools > Toggle device toolbar, pick an iPhone) and reload.

## Good to know

- **It's for mobile.** On X's desktop site there's no swipe-up feed, so Hidr changes nothing there.
- You need to be signed in to X to see the swipe-up feed, so there's nothing to stop while signed out.
- X tests different designs on different accounts and is moving to a new web app. If the feed ever slips through with **Block scrolling**, switch to **Send me back to the post**, which only looks at the page address and keeps working.
- **Send me back to the post** works like pressing Back when X opened the feed for you, with no reload. If you open a feed link directly, it loads the post page.
