# BGCAP (Bilal Ghouri Cap) — Mobile Install & Play Store Checklist

**Owner / Admin:** Bilal Ghouri

Is bundle (`bgcap_pwa_bundle.zip`) mein yeh files shamil hain:
- `index.html` — aap ki poori BGCAP app
- `manifest.json` — mobile app name, theme color aur icons config
- `sw.js` — offline support Service Worker (PWA requirement)
- `icon-192.png` aur `icon-512.png` — BGCAP app icons

## Step 1: Online Free Host Karein
1. `bgcap_pwa_bundle.zip` ko unzip (extract) karein.
2. [Netlify Drop](https://app.netlify.com/drop) kholein (ya GitHub Pages / Firebase Hosting use karein).
3. Extracted folder ko drag & drop karke upload karein — aap ko aik `https://...` link mil jayega.

## Step 2: Mobile Par Install Karein
1. Woh `https://...` link apne Android phone ke **Chrome** browser mein kholein.
2. Top-right menu (`⋮`) → **Install app** ya **Add to Home screen** dabayein.
3. **BGCAP** icon aap ke phone screen par bilkul asli app ki tarah aa jayega.

## Step 3: Real Users ke Liye Backend Connect Karein (Play Store Se Pehle Zaroori)
Abhi yeh app browser mein local demo mode par chalti hai. Real logon ke liye:
- **Login & Admin Security:** [Firebase Authentication](https://firebase.google.com/docs/auth) (Google Sign-In + Phone OTP + sirf Bilal Ghouri ke liye Admin role).
- **Online Chat, Groups, Feed & Reels:** **Firebase Firestore** + **Cloud Storage**.
- **Real Live Streaming:** **LiveKit** ya **YouTube Live**.
- **18+ Content Safety Moderation:** Cloud AI image/video moderation service.
- **Cloud AI Image & Video:** Gemini / Imagen / Veo APIs (server ke zariye).

## Step 4: Android `.aab` File Banayein
1. [PWABuilder](https://www.pwabuilder.com/) kholein.
2. Apni live `https://...` site ka link enter karein.
3. **Package for Stores → Android** select karke `.aab` (App Bundle) download karein.

## Step 5: Google Play Store Par Publish Karein
1. [Google Play Console](https://play.google.com/console/) account banayein (one-time **$25** fee).
2. **Create app** dabayein → naam **BGCAP** rakhein.
3. App icon (`icon-512.png`), phone screenshots, short description, aur **Privacy Policy** URL add karein (18+ ban policy zaroor likhein).
4. `.aab` file upload karke **Production / Testing** review ke liye submit karein.
