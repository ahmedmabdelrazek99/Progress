# Overload — Web App for Your Phone

**What this is:** a zip file containing a website. You upload it to a free hosting service, get a link, open the link on your phone, and add it to your home screen. It then looks and works just like a real app.

**Total time:** 5 minutes. No computer required if you do it all from your phone.

---

## The easiest path — Netlify Drop

1. Go to **https://app.netlify.com/drop** on your phone or computer.
2. You'll see a big dashed box that says "Drag and drop your site output folder here."
3. **Unzip** the `overload-pwa.zip` file I sent you (any file app can do this — on your phone, tap the zip and choose Extract).
4. **Drag the unzipped `overload-pwa` folder** onto the dashed box. On a phone, tap the box, pick "Upload files", and select all files inside the folder.
5. Wait ~10 seconds. Netlify will give you a URL like `https://glorious-cupcake-12345.netlify.app`.
6. **Open that URL on your phone** (Chrome or Safari).
7. Tap the browser menu (three dots on Chrome, share icon on Safari):
   - **Android Chrome:** tap "Install app" or "Add to Home screen"
   - **iPhone Safari:** tap share icon → "Add to Home Screen"
8. Done. The dumbbell icon appears on your home screen. Tap it — it opens full-screen, no browser bar, looks like a real app.

---

## Alternative — GitHub Pages (free forever)

If you want a permanent URL that never changes and don't mind making a free account:

1. Go to https://github.com and sign up (free).
2. Click the "+" top right → "New repository".
3. Name it `overload`, make it public, click "Create repository".
4. On the new empty repo page, click "uploading an existing file" link.
5. Drag all files from the unzipped `overload-pwa` folder into the upload area.
6. Scroll down, click "Commit changes".
7. Click "Settings" (top of repo) → "Pages" (left sidebar).
8. Under "Source", pick **main** branch and **/ (root)** folder. Click Save.
9. Wait 1 minute, then visit `https://yourusername.github.io/overload/` — that's your app URL forever.
10. Open on phone → Add to Home Screen (same as above).

---

## What you get

- Tap the icon on your home screen → full-screen app, no browser UI.
- Works offline once opened (after the first load it's cached).
- All your workout data is saved on your phone in the browser's storage.
- Rest timer beeps, vibrates, and shows a notification.
- The dumbbell icon appears wherever Android puts app shortcuts.

## Important notes

- **Notifications:** the first time you tap "Enable notifications" in Settings, Android will ask permission. Say yes. Notifications only fire if the phone is unlocked and the app is still open or recently backgrounded — that's a browser limitation, not something I can fix without a real native app.
- **Data backup:** your workout data lives on your phone. If you uninstall the app from your home screen, clear your browser data, or reset your phone, the data is gone. The data persists as long as you don't do any of those things.
- **Offline:** works offline once you've loaded it while online once. The first load requires internet.

## If you get stuck

Tell me exactly where — "Step 4 didn't work" or "I got to the URL but the page is blank" — and I'll help. The most common issue is forgetting to unzip before uploading, or uploading the outer folder instead of the files inside it. Netlify needs to see `index.html` at the top level.
