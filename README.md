# Ava 1.0 — Android-first companion prototype

This is a starter PWA you can host from your phone. It includes Ava's reference image, a chat UI, local conversation history, browser speech output, and optional speech input.

## Important current limitations
- The app is in **demo mode** until an AI backend URL is configured. Demo replies are simple local responses, not a real AI model.
- Chat history is stored in this browser's local storage. It is not yet encrypted or synced and can be lost if browser data is cleared.
- Do not put an AI provider API key in the app's browser code or settings. The next step is to create a server-side proxy (for example, a Cloudflare Worker) and store the key as a server secret.
- Browser speech recognition and voice availability vary by Android browser.

## Host it from your phone
One phone-friendly route is GitHub Pages:
1. Create/sign in to a GitHub account in Chrome.
2. Create a new public repository named `ava-companion` (this prototype contains no API key or personal chat history).
3. Upload the contents of this ZIP, keeping the `assets` folder.
4. In repository Settings → Pages, enable deployment from the `main` branch and `/ (root)`.
5. Open the published HTTPS site in Chrome on Android.
6. Chrome menu (⋮) → **Add to Home screen** or **Install app**.

The exact GitHub menus can vary on mobile. The site must be served over HTTPS for PWA installation/service worker support.

## Next development step
Set up a private AI backend endpoint that accepts:
`POST {"messages":[{"role":"user","content":"..."}],"message":"..."}`
and returns:
`{"reply":"Ava's response"}`
Then open Ava's gear icon and enter the backend `/chat` URL.

Before using real personal conversations, add server-side authentication, rate limits, encrypted storage, and a clear data deletion control. The current prototype is not a secure private production app.
