![Hop browser for Mac](images/banner.jpg)

[简体中文](README.md) · English

# Hop

Save the details you type every day, let an AI assistant work on a page for you, and keep track of your content and stores in one window.

<a href="https://github.com/ldd502966120-ux/hop/releases/latest"><img src="images/download.png" width="230" alt="Download the latest version for Mac"></a>

**macOS 26 or later** · One ZIP for Apple silicon and Intel Macs. Website downloads are coming soon at [hop.800liangshan.com](https://hop.800liangshan.com/).

iPhone version · in App Store review · [1.0.0 release notes](release-notes-1.0.0.md)

## Everyday browsing

- **Sign in and fill forms.** Save website passwords in the system Keychain. Keep an address or billing name on a form card and pick it the next time you need it.
- **Let your own AI use it.** On Mac and Windows, AI such as Claude or Codex connects to Hop over MCP and can open pages, click and fill forms in sites where you are already signed in. Approve once per computer; actions need no step-by-step confirmation by default, and you can turn on "Ask before sensitive actions" in Settings. Click **Stop AI** whenever you want to take over.
- **Creator Studio.** Plan your next episode, check your calendar and follow audience trends across connected platforms.
- **Commerce Studio.** Import store reports to review daily sales, orders and refunds, then look at what each product contributes to profit.
- **Full-page translation.** Translate the page you are reading and switch back to check the original wording.
- **Video and casting.** Adjust speed and choose subtitles on compatible videos. Services such as YouTube and Netflix, as well as DRM-protected videos, use the site's player. On iPhone, use AirPlay to watch on a bigger screen. Builds with local device discovery can also connect to compatible DLNA TVs.

## Screenshots

These examples use sample data. Select an image to see it at full size.

**Creator Studio** · Start your first episode and see where audience trends will appear as data comes in.

[![Creator Studio ready for its first episode](images/creator.jpg)](images/creator.jpg)

**Commerce Studio** · Review sales trends in the dark overview, then compare stores by platform.

[![Commerce Studio overview in dark mode](images/commerce.jpg)](images/commerce.jpg)

**Product profit** · Compare gross profit, refunds and ad spend to see what is left from sales.

[![Product contribution profit for a sample store](images/product.jpg)](images/product.jpg)

**AI activity** · Review the site your assistant opened, the controls it clicked and the step you approved.

<a href="images/actions.jpg"><img src="images/actions.jpg" width="440" alt="Step-by-step history of a sample AI task"></a>

**Form cards** · Keep the details you reuse and leave the other fields empty.

<a href="images/forms.jpg"><img src="images/forms.jpg" width="350" alt="A sample work profile for filling forms"></a>

## Install

1. Open the [latest release](https://github.com/ldd502966120-ux/hop/releases/latest) and download under **Assets**: `Hop-Mac.zip` for Mac, `Hop-Windows-x64-setup.exe` for Windows 10 / 11 (arm64 for Snapdragon laptops; if SmartScreen appears choose "More info → Run anyway"), or `Hop-Android.apk` for Android 8.0+ (a plain browser without AI control or workbenches).
2. On Mac, double-click the ZIP to extract **Hop.app**.
3. Drag **Hop.app** into **Applications** and open it from there.

## FAQ

**Will it run on my Mac?** Choose **About This Mac** from the Apple menu. You need macOS 26 or later. The same download runs on Apple silicon and Intel Macs.

**Do I need a subscription or an account?** Hop is free, has no ads and requires no Hop account. Sites you visit may ask you to sign in.

**Can the AI see my passwords?** It cannot read or fill password, one-time code or payment card fields. Private windows are hidden from the assistant. You handle sign-in yourself.

**How do I install it on iPhone?** The iPhone version has been submitted for App Store review. The App Store link at the top will be available after release.

## Privacy and feedback

Hop does not collect user data. Sites you visit and third-party AI assistants you connect have their own privacy policies. [Read the privacy notice](https://hop.800liangshan.com/en/privacy.html)

To report a problem, include your system version and the steps that led to it in [GitHub Issues](https://github.com/ldd502966120-ux/hop/issues). Hide personal details in screenshots before posting.

## Copyright and acknowledgements

© 八百里水泊梁山. All rights reserved. Hop is closed-source. This page distributes installers and product information.

Thanks to mdldm for the [Maitian component](https://github.com/CzzzzzzJ/mdldm-maitian) (MIT) and the [publisher component](https://github.com/CzzzzzzJ/mdldm-maitian-publisher) (Apache 2.0), to VideoLAN for VLC / VLCKit, and to Sparkle for updates in the direct-download edition. Third-party components retain their respective copyrights and licenses.
