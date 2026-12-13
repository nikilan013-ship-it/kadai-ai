# Phone & other PCs: what the owner does

Kadai AI keeps running and saving everything on the shop PC. Remote access lets a phone or another PC open it from
anywhere through **your own Cloudflare Tunnel** on **your own domain**. The shop PC must stay switched on, online,
with Kadai AI running.

Cloudflare's guide: https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/create-remote-tunnel/

## 1. Cloudflare (once, about 10 minutes)

1. Your domain must be on your Cloudflare account (the free plan is enough).
2. Cloudflare dashboard → **Networking → Tunnels** (older screens: Zero Trust → Networks → Tunnels) →
   **Create a tunnel** → name it `kadai-ai` → choose **Windows**.
3. Cloudflare shows an install command with a long token starting `eyJ`. **Do not run it** (that would install a
   Windows service that keeps running even when you turn remote access off). Copy it.
4. On the tunnel: **Routes → Add route → Published application**. Subdomain `kadai`, your domain,
   Service URL `http://127.0.0.1:4310`. Leave "HTTP Host Header" empty.
5. Recommended: SSL/TLS → Edge Certificates → **Always Use HTTPS** on.

## 2. Kadai AI on the shop PC

1. Setup → **Phone & other PCs**.
2. Public hostname: `kadai.yourdomain.com`. Tunnel token: paste what you copied. **Save.**
   The token is stored encrypted for your Windows account and never shown again.
3. cloudflared: click **Get cloudflared** (downloads Cloudflare's official file and keeps it only if Windows
   confirms Cloudflare signed it), or install it yourself from
   https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/
4. **Turn on.** Then **Check from the internet**. It should say "Working". DNS can take a few minutes the first time.

Turning it off (from the PC, or from a paired phone) stops the tunnel at once.

## 3. Each phone or PC (once per device)

- **Android:** open `https://kadai.yourdomain.com` in Chrome, pair and log in (below), then tap Chrome's menu ⋮ →
  **Install app** (some phones: **Add to Home screen** → **Install**). Chrome turns Kadai AI into a real Android app
  (a WebAPK) with its own icon that opens full screen. No APK file or Play Store needed. Setup → Phone & other PCs →
  "Install on your phone" has the same steps.
- **iPhone:** open the address in Safari, pair and log in, then Share → **Add to Home Screen**.
- **Another PC:** open `https://kadai.yourdomain.com` in Chrome, Edge or Safari.

The device shows a 6-digit code. On the shop PC (or an already paired phone) open **Decisions**, find
"Pair a new phone/PC … code 123456", check the code matches, tap **Approve**. Then log in as usual: the owner with
the PIN, workers with phone + PIN (you approve workers as on the PC).

Remove a lost or old device in Setup → Phone & other PCs → Paired phones and PCs → **Remove**: it is logged out at
once and must pair again.

## WhatsApp messages through the same tunnel

While remote access is on, Connect → WhatsApp shows the public webhook address,
`https://kadai.yourdomain.com/webhooks/whatsapp`. Paste it as the Callback URL in Meta's App Dashboard → WhatsApp →
Configuration, with the verify token shown there. This one address is open to Meta without pairing; it accepts only
Meta's verify check (needs the verify token) and deliveries signed with your app secret.

While the tunnel is off (remote access off, PC asleep or offline) WhatsApp messages do not reach Kadai AI, and Kadai AI
cannot fetch them later: WhatsApp has no way to list past messages. Meta retries a failed delivery for a while; anything
it gives up on is lost.

## What protects it

- Only your tunnel hostname is accepted, and only while remote access is on; plain http is refused.
- Every phone/PC must be paired with a code you approve; codes expire after 10 minutes.
- Logins and pairing through the tunnel are rate limited; logins keep the 5-wrong-tries lock.
- Login cookies through the tunnel are Secure (https only), HttpOnly and SameSite=Strict.
- Owner-account creation, tunnel settings and the desktop app's internal routes cannot be used through the tunnel.
- Workers see exactly the screens you gave them, same as on the PC; money figures stay hidden from them.

## Notifications on Android

The app installed from Chrome does not show notifications yet: open it and check Decisions.
