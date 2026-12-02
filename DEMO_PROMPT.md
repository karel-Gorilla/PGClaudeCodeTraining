The folder `ScreenOverview/` contains the design of a mobile app: every screen, grouped per flow (one PDF per section). Build this app as a **working, clickable prototype** that comes as close as possible to the real product. It should look like the designs and actually work, not just link screens together.

## Step 1: Study the designs first
- Open every PDF and go through every screen. Make a list of all screens, which flow each one belongs to, and how the user moves from one to the next (buttons, back, errors, success states).
- Write down the design system: colors, typography, spacing, corner radius, shadows, icons, and button and input styles. Match them closely.
- Look for logic hidden in the screens: validation rules, password strength, progress percentages, timers, codes, empty and error states.

## Step 2: Build it
**Tech constraints**
- Plain HTML, CSS and JavaScript. No framework, no build step, no npm, no server.
- It must work by **double-clicking `index.html`**. So use classic `<script>` tags, not ES modules.
- Store all data in `localStorage`, and seed it with realistic, consistent demo data (names, projects, addresses, history). Add a demo login and put it in the README.
- Put the app in an `app/` folder, with code split into sensible files (one file per area or flow, plus shared UI components and a data/logic store).

**Look and feel**
- On desktop, show the app inside a phone frame. On a narrow screen, it fills the whole screen.
- Crop illustrations and photos from the PDFs and use them as assets. Use the same font as the designs.
- Support every language and the dark mode if the designs show them.

**Make it really work**
- Every button, form and flow has to work: validation, error messages, loading states, state that persists after a refresh.
- Simulate everything that would need a backend or a native phone, so the demo still feels real:
  - E-mail and SMS (codes, reset links) arrive in a **demo inbox**, with a fake notification sliding in on the phone.
  - GPS, biometrics, permission dialogs and push notifications are recreated in the page.
- Add a **Demo controls** panel next to the phone. It's used to set things the user can't do from the app: switch location, approve or verify something now, trigger events (such as an emergency or an invitation), and **reset all demo data**.

**Gaps in the designs**
- If a screen or state is missing (empty states, back buttons, confirmations), add the most obvious solution in the same style.
- Fix obvious typos and contradictions in the designs, and keep track of every choice you make.

## Step 3: Check and document
- Go through every flow yourself, from start to finish, and compare the result with the PDFs. Fix any differences.
- Write `app/README.md`: how to open it, the demo login, what to try in a demo, and the folder structure.
- Write `app/LIMITATIONS.md`: what is simulated and what would be needed for real (backend, native app). List what you added or changed compared to the designs, and why.

## Step 4: Open it on my phone
When the prototype is finished, give me a temporary public https link so I can open the app on my phone, on any network:
- Inside `app/`, start `python -m http.server 8000 --bind 127.0.0.1` in the background.
- In the background, start a Cloudflare quick tunnel: `cloudflared tunnel --url http://localhost:8000`. It is installed under `C:\Program Files (x86)\cloudflared\`. If it isn't installed, install it with `winget install --id Cloudflare.cloudflared -e`.
- Find the `https://….trycloudflare.com` link in the tunnel output, check that it loads the app, and give me the link.

Work on your own until the prototype is finished. Only ask me something if you are truly stuck.
