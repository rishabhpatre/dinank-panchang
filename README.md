# आजचे पंचांग — Dinank

An elder-friendly, offline-first **Kalnirnay-compatible** Indian Panchang web app (PWA) designed for older adults in **मराठी (Marathi)**, **हिन्दी (Hindi)**, and **English**.

## What's Inside (`docs/`)
Ready to deploy directly with **GitHub Pages** — zero build step, zero external CDN dependencies, works offline once opened!

- `docs/index.html` — Large-print, 3-tab mobile app (**आज / महिना / विचारा**) with:
  - **Verified offline Panchang engine** (Drik Ganita • Lahiri Ayanamsa • Amanta • Mumbai default reference)
  - Exact **local Moonrise** (verified for Sankashti Chaturthi), **Sunrise / Sunset**, **Rahu Kaal**, **Abhijit Muhurat**, **Adhika Maas**, and annual festivals (**Gudi Padwa, Ram Navami, Ganesh Chaturthi, Dasara, Diwali, Makar Sankranti, Dattatreya Jayanti**)
  - **Read Aloud (`ऐका / सुनें / Listen`)** via native browser speech (`mr-IN` / `hi-IN` / `en-IN`)
  - **Voice Ask (`बोलून विचारा`)** + 5 giant one-tap question cards
  - **One-tap WhatsApp share** (`wa.me`)
  - **A+ larger text** toggle and saved language/city preferences
- `docs/manifest.json`, `docs/sw.js`, `docs/icon.svg` — Full offline **Add to Home Screen** PWA support for iPhone & Android
- `docs/.nojekyll` — Disables Jekyll on GitHub Pages

## Deploy to GitHub Pages (2 minutes)
1. Push this folder to a GitHub repository.
2. Go to **Repository → Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/docs`**, then click **Save**.
5. Open `https://<your-username>.github.io/<repo-name>/` on your iPhone or Android!

## Install on an Elder's iPhone (No Xcode / No $99 Fee!)
1. Open the GitHub Pages URL in **iPhone Safari**.
2. Tap **Share (□↑) → Add to Home Screen → Add**.
3. *(Optional for clearest voice)* Go to **iPhone Settings → Accessibility → Spoken Content → Voices → Marathi / Hindi** and download the **Enhanced** voice over Wi-Fi.
4. Works just like a native app — **including real Marathi/Hindi audio & offline access!**

## Next Step: Optional On-Device Gemma 4 E2B
When ready to go native on iOS/Android for free-form offline spoken Q&A:
- **Core App (Tier 1):** Tiny, instant, zero AI download (this exact math engine + native `AVSpeechSynthesizer` / `TextToSpeech`).
- **Optional Tier 2:** Add **Gemma 4 E2B** (~2.6 GB via **LiteRT-LM**) on newer phones for conversational Q&A grounded strictly in the computed Panchang JSON.
