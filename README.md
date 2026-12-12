# Portal Summons

<img src="assets/banner.svg" alt="Portal Summons, a captive portal field kit" width="100%">

[![live](https://img.shields.io/badge/live-adam--zs.github.io%2Fportal--summons-e0a458?style=flat-square)](https://adam-zs.github.io/portal-summons/)
[![static](https://img.shields.io/badge/single%20file-no%20build-6fcf8c?style=flat-square)](#)
[![backend](https://img.shields.io/badge/backend-none-6fcf8c?style=flat-square)](#)
[![license](https://img.shields.io/badge/license-MIT-8f979f?style=flat-square)](LICENSE)

A small static page that helps you find and open the captive portal login screen on a network you are allowed to use. Made for phones. One file. No backend, no trackers, no dependencies.

> **Educational use only.** Use this on networks and devices you have permission to use. It does not break encryption or collect credentials.

## What it does

- Probes seven known captive detection endpoints (neverssl, apple, gstatic, msft, firefox, example, cloudflare).
- Sweeps the common private gateway addresses and shows which one answers when there is no internet.
- Gives you one tap links that open the login page raw in your browser.

## Live site

https://adam-zs.github.io/portal-summons/

## Use it on a phone

1. Open the site once while you have normal internet, then add it to your home screen so it opens when you are behind a portal.
2. Tap **Sweep gateways**. The chip that answers is your portal. Tap it and the login page opens.
3. After you log in, run the probe matrix again to confirm the network is actually open.

Pages served over https cannot send http requests to local gateways, so the page switches to link mode automatically when hosted. Tapping a row or a chip navigates to the portal. Open the file from storage to run the probes on their own.

## Similar to neverssl.com, upgraded

This is the same idea as neverssl.com. A plain http page that never redirects, so a captive portal can intercept it and put its login screen in front of you. neverssl gives you one URL and one shot. This gives you seven detectors, a gateway sweep for when nothing even resolves, and phone first one tap links. Same purpose, more reach.

It does not bypass authentication or break any encryption. It gets you to the login page reliably, on more networks, from a phone. Then you log in like normal.

## iPhone kit

iOS gives you no root, no MAC spoof of another device, and no tunnels from Safari. So the iPhone kit covers the two holes a phone can actually reach.

- **Am I in** (`am-i-in.html`): checks 443 to any IP, whether encrypted DNS is reachable, and whether a normal hostname loads. It tells you in seconds if this network already leaks a path out.
- **Encrypted DNS profile** (`dns.mobileconfig`): install it in Settings, General, VPN and Device Management. It switches iOS to DNS over HTTPS, which rides port 443. On a portal that only hijacks plain DNS, this gets you online with no login.
- **Rotate your private MAC**: Settings, Wi-Fi, tap the (i), toggle Private Wi-Fi Address off and on. Portals that grant free minutes per device usually hand you a fresh window.

## What it does not do

A website can never grant wifi on a fully walled portal. The gate is enforced at the router, not in the browser, so no page can fake the login. McDonald's and most malls block everything until you authenticate. On those networks the only free path is a hotspot from a device that is already logged in, or logging in once. This kit finds and opens the portal, and exploits a DNS only gate when one exists. It does not break encryption and it does not fake authentication.


## Hosting

GitHub Pages and Vercel both work for a static page. GitHub Pages is what this repo uses. The live copy is the guide and link launcher. For active probing on the go, download `index.html` and open it from your phone storage.

## Files

```
index.html          the whole site, one file
am-i-in.html        network leak tester
iphone.html         the iOS specific kit
dns.mobileconfig    encrypted DNS profile for iOS
assets/banner.svg   the header art
LICENSE             MIT
```

## License

MIT. See [LICENSE](LICENSE). Educational use only.
