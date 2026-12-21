# Anime Multiverse Auction — Android starter

## Contents
- `index.html`: the two-player online auction game.
- `manifest.webmanifest`, `sw.js`, `icon.svg`: installable web-app assets.
- `capacitor.config.json`, `package.json`: Android wrapper starter.

## Important
This is the **source project**, not a signed APK. To produce an APK:
1. Install Node.js and Android Studio on a computer.
2. Run `npm install`.
3. Run `npx cap add android`.
4. Run `npx cap sync android`.
5. Run `npx cap open android`, then build an APK from Android Studio.

## Hosting and online play
Host the web files on an HTTPS host (for example Netlify). Both players can use different internet connections. PeerJS provides signaling and WebRTC attempts a direct peer connection; some restrictive mobile networks/NATs may require a TURN relay server for reliable connectivity. This prototype does not include a paid TURN service or a dedicated authoritative backend.

## Test
1. Open the hosted page on two different phones.
2. Phone A: enter a name and create a room.
3. Phone B: enter a name, choose join, enter the five-character code.
4. Test bids in both directions.

Do not publish secrets or private keys in the HTML. This prototype is a starting point and needs real-device testing before release.
