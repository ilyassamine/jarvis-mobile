J.A.R.V.I.S. MOBILE — starter PWA

Upload all files in this folder to the root of a GitHub repository.
Enable GitHub Pages:
Repository > Settings > Pages > Deploy from a branch > main > /(root) > Save.

Open the published HTTPS site in Chrome on Android.
Chrome menu (⋮) > Add to Home screen / Install app.

Current prototype:
- Tap-to-speak voice input where browser SpeechRecognition is supported.
- British English speech output using an available en-GB system voice.
- A few local demo commands (time, date, open Google, open YouTube).
- PWA installation and basic offline shell.

Not yet included:
- A connected online AI model. Do not put a private API key in index.html.
- Always-on/background wake word. This prototype listens only after tapping the microphone.
