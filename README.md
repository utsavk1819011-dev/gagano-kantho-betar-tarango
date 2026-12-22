# 95.6 FM Gagano Kantho Betar Tarango

Single-file web radio tuner and operator studio for **গগন কণ্ঠ বেতার তরঙ্গ**, operated by Utsav Khan.

## Deploy

The GitHub Actions workflow in `.github/workflows/pages.yml` deploys the repository root to GitHub Pages when changes are pushed to `main`. In the repository settings, enable **Pages → Build and deployment → GitHub Actions**.

## Listen

The site opens in listener tuner mode. To share a listener-only link, use the Operator Studio's **Copy Listener Link** control; links use `?mode=listener&room=<roomId>`.

## Operator Studio

Open **Operator Studio** and enter the studio passphrase to unlock the operator controls for the current browser session. The app mixes microphone, generated station chime, and locally selected audio through Web Audio, then sends the audio to listeners over PeerJS/WebRTC. Microphone access requires HTTPS and user permission.

The operator gate is client-side only. This static app cannot provide server-side authentication or protect broadcast controls from someone inspecting the downloaded app; do not use it as an access-control boundary for sensitive broadcasts. The passphrase itself is verified by a SHA-256 digest and is not added to listener URLs.

## Connectivity

PeerJS uses public Google STUN servers to establish direct audio connections. Some firewalls and NATs block direct peer-to-peer media; the app reports connection failures and retries with backoff. Same-browser tabs can still synchronize station metadata using BroadcastChannel, but this fallback does not relay audio between devices.
