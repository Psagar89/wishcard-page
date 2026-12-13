# 🎄 WishCard.page — Premium Christmas Card Maker (v2)

Poster-style Christmas cards with cinematic motion. Pick a design, add names + message,
get a magic link. Receiver taps the gift 🎁 → card opens like a movie poster
(camera push-in, kinetic typography, snowfall, confetti, Jingle Bells).

Zero budget · No backend · Upload the whole `wishcard` folder to deploy.

## ✨ What's new in v2 (premium upgrade)

- **12 poster designs** — tumhari saved images `images/` folder me optimized (fast load):
  Gold Velvet, Bokeh Baubles, Red Garland, Line Tree, Gift Tree, Santa Gift,
  Santa Board, Santa Door, Gold Tree, Cream Santa, Green Script, Stage
- **Live poster preview** — design badalte hi bada preview, gold sparkles, glass message panel
- **Motion (bang-motion techniques)** — this upgrade applies methods from
  [bang-motion](https://github.com/bangtutorial/bang-motion) (MIT, by Bang Tutorial):
  - Kinetic typography: "Merry Christmas!" letters fly in one-by-one (`GSAP power4.out`, stagger)
  - Camera push-in on gift open (poster scales in from 1.2×) + slow Ken Burns zoom (2-layer)
  - Parallax: poster drifts slightly with finger/mouse move
  - Light-leak glow + vignette, persistent snowfall world
  - Animated gold shimmer heading, message lines rise in sequence
  - **Replay button** — receiver can replay the magic anytime
- Fonts: Great Vibes (script) + Playfair Display (premium serif), GSAP via CDN with graceful fallback
- `prefers-reduced-motion` respected

> Note: bang-motion repo ek **agent skill** hai (npm package nahi) — `../bang-motion/`
> me clone installed hai; uski `SKILL.md` + `assets/starter-opener.html` padh ke
> unki motion techniques is page pe apply ki gayi hain (MIT license credit upar diya hai).

## 📱 Use kaise karein
1. Friend ka naam + apna naam likho
2. Message preset choose karo ya apna likho
3. Poster design pick karo (12 thumbnails)
4. **Generate My Card Link** dabao → WhatsApp share ya Copy Link

## 🚀 Deploy FREE (poora folder upload karo, images/ ke saath!)
- **Netlify Drop:** https://app.netlify.com/drop — is `wishcard` folder ko drag karo
- **GitHub Pages:** repo me `index.html` + `images/` upload → Settings → Pages
- **Vercel / Cloudflare Pages:** folder import karke deploy

## 💰 Earn (order me karo)
1. `index.html` me `MY_WHATSAPP` apne number se badlo → har card pe "Chat on WhatsApp" lead line
2. ✅ `AFFILIATE_TAG` = `psempirestudi-21` set hai (Amazon Associates live) → 🎁 gift button commission
3. Traffic aane pe AdSense/Monetag code dono "Ad slot" boxes me lagao
4. Ready-made template bech sakte ho

## ⚠️ Images note
Images tumhari saved Pinterest pins hain (`/sdcard/Pictures/100PINT/Pins/`, Dec 13 wali 12 images).
Personal/viral sharing ke liye perfect hain. Commercially bechne se pehle original rights check kar lena.

## ✏️ Customize
- Design add karna: image `images/` me daalo, `index.html` ke `THEMES` array me ek line add karo
- Purana v1 backup: `../wishcard-v1-backup/index.html`
