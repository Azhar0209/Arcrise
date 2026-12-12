# 📦 ARCRISE — Android APK Releases & Version Archive

Official distribution channel for ARCRISE Android Application Packages (`.apk`).

---

## 🚀 Current Release: `v1.5.2` (`Build 152` · Recommended)

| Property | Value |
| :--- | :--- |
| **Filename** | `Arcrise-v1.5.2-debug.apk` |
| **Package ID** | `com.azzyystudio.arcrise` |
| **Target OS** | Android 8.0+ (API 26+) up to Android 15 (API 35) |
| **Build Type** | Debug / Sideload Verified (`versionCode 152`) |
| **Architecture** | Universal (arm64-v8a, armeabi-v7a, x86_64) |
| **Size** | ~55+ MB (with 24 interactive offline 3D workout `.glb` models) |
| **Release Date** | December 2026 |

---

## 📋 Version History & Changelog

### **v1.5.2 (Build 152) — Chiseled 3D Athlete Quality, Grounded Floor Stage & Compliance** *(Latest)*
- **3D Athlete Definition & Floor Contact:** Rebuilt the 3D form guide with sculpted V-taper shoulders/pecs/6-pack anatomy, smooth anti-jagged muscle highlights, ACESFilmic lighting, `2048px` shadows on a grounded gym floor pedestal, and live SkinnedMesh sole grounding so feet never float in air.
- **Auth & Compliance Fixes:** Fixed login `Processing...` lockups, Google Sign-In cancel recovery, Password Reset links, `13+` age confirmation, DMCA/unsubscribe notices, and offline self-hosted fonts.

---

### **v1.5.0 (Build 151) — Auth Sign-In Hang Fix, Google Cancel Recovery & Web Reset**
- **Fixed Auth Listener Lock (`Processing...` Hang):** Fixed `cancelledRef` reference bug in `onAuthStateChanged` and added bounded timeouts around Firestore hydration so Email/Password, Google, and Sign-Up sign-ins never freeze.
- **Google Cancel Recovery:** Added focus/visibility recovery, 25s OAuth timeout, and instant **Cancel & retry** escape hatch when backing out of Google Sign-In mid-flow.
- **Website Password Reset Routing:** Added root query forwarding on `index.html` (`?mode=resetPassword&oobCode=...` -> `/dist/`) alongside the dedicated in-app Reset screen.

---

### **v1.4.10 (Build 150) — Reliable In-App Password Reset & Recovery**
- **Fixed Mobile Password Reset Flow:** Tapping **Forgot password?** now opens the dedicated dark/gold **ARCRISE Password Reset** screen directly with a 60s anti-double-send cooldown so older links aren't accidentally invalidated.
- **Android `continueUrl` & Paste-Link Recovery:** Fixed `https://localhost/dist/` redirect bug on Capacitor Android (`https://arcrise.netlify.app/dist/` fallback) and added direct in-app Paste Reset Link / Code recovery (`verifyResetOobCodeInApp`).

---

### **v1.4.9 (Build 149) — Muscular 3D Form Models, Curled Hand Grips & Equipment**
- **Muscular 3D Athlete & Contrasting Hands:** Sculpted upper/lower body musculature while keeping fingers and joints crisp (`0mm` bloat) with high-contrast slate hands for clear grip reading.
- **3D Equipment, Form-Path & Slow-Mo:** Added attached barbells, hex dumbbells, floor mats, Wall Sit wall, curled-fist finger wraps around weights, **`Grip`** zoom preset, **`0.25×`** slow-mo, golden Form-Path curves, and live rep-phase cues.

---

### **v1.4.8 (Build 148) — 3D Proper Form Modal & Touch Interaction Fix**
- **3D Form Modal Fix:** Moved `<Workout3DDemoModal>` and `<ForceUpdateScreen>` into root `App` rendering so every **3D Form** button and library card opens immediately.
- **Smooth 360° Controls:** Eliminated 60fps React re-renders during playback, added `touchAction: 'none'` directly on the WebGL canvas, added `ResizeObserver` sizing, proportional floor/standing camera presets, and WebGL context cleanup when switching among all 24 `.glb` models.

---

### **v1.4.7 (Build 147) — Interactive 3D Anatomical Workout Demos & Lean Asset Pipeline**
- **Interactive 360° 3D Workout Form Demos:** Powered by `OpenGym3D` (MIT), tap **3D Form** on any workout exercise or browse the 24-model **3D Proper Form Library** with OrbitControls rotation, Play/Pause, rep scrubber, `0.5× / 1× / 1.5×` speed, Front/Back muscle heatmaps, and step-by-step form cues.
- **Asset Cleanup:** Removed unused legacy `.wav` duplicates, third-party template demos, and redundant bundle copies so every megabyte powers real offline 3D training.

---

### **v1.4.6 (Build 146) — Upgraded Pro Experience & Google Play Store Readiness**
- **High-Conversion ARCRISE Pro Screen:** Added 90-day milestone target date, daily cost comparison table (`~₹1.64/day`), verified early-tester reviews, inline FAQ accordion with 7-day refund guarantee, and sticky bottom CTA.
- **Play Console Compliance:** Removed `USE_EXACT_ALARM` in favor of safe `canScheduleExactAlarms()` fallback guards and updated release bundle signing.
- **Website & Store Polish:** Updated release links, tester reviews section, FAQ, and distraction-free execution messaging.

---

### **v1.4.5 (Build 145) — Official ARCRISE Branding & Verified Gmail OTP Auth**
- **Official ARCRISE Identity & Animated Intro:** Updated app package (`com.azzyystudio.arcrise`), launcher icons, figure emblem, gold wordmark, and splash animation (`arcrise-intro.mp4`).
- **Real Gmail 6-Digit OTP & Strict Firebase Auth:** Server-verified OTP delivery via `/.netlify/functions/auth-otp` and Firebase Authentication Email/Password enforcement.
- **100% Ad-Free Experience:** Removed ad units and ad telemetry across all screens and focus/workout flows.
- **DesignBookmark Motion UI:** Integrated 4-substep spring animations across Password Strength field, OTP Code merge, Stat Card telemetry, and Swipe Quotes stack.

---

### **v1.3.4 (Build 134) — Sovereign Force Upgrade Protocol, Gifting Layout & Quotes Fixes**
- **Enforced Protocol Upgrade Gate (Mandatory Version Enforcer)**:
  - Older or deprecated APKs are immediately hard-locked with an uncloseable full-screen upgrade barrier.
  - Prevents athletes from running outdated builds when a new release is deployed, safeguarding data schemas, streak integrity, and security.
  - Dual-tier remote policy check: reads live `version.json` (GitHub/Netlify CDN) and Firestore `system_config/app_version` with offline cache persistence.
  - Hardware back button lockdown: prevents dismissing the update screen on Android devices.
  - Direct 1-tap APK download button and live "Check for Protocol Updates" button in Settings and Founder Gifting Console.
- **Sovereign Gifting Console Layout Overhaul**:
  - Fixed horizontal overflow and text clipping on mobile viewports.
  - Converted Master VIP and Custom Code rows into responsive stacked cards with 2-column full-width `[ 📋 Copy Code ]` and `[ 💬 WhatsApp ]` buttons.
- **Universal Gift Code Redemption**:
  - Prominent gold **`🎟️ Redeem Gift Code / VIP Pass`** button now accessible from Profile Screen, Pro Hub, and Arc Executive Slide Menu for all athletes.
- **Instant Obsidian Skeleton Loading**:
  - Eliminated initial empty black space on startup with pure-CSS and React dashboard shimmer skeleton.
- **Quotes Deck Swipe Physics & Touch Isolation**:
  - Fixed swipe-to-flip conflict (drag distance suppresses click flip).
  - Isolated vertical scrolling (`touch-action: pan-y`) so habit scrolling is never hijacked.

---

### **v1.3.3 — Sovereign Founder Gifting Suite & VIP Whitelist Engine**
- **Founder Sovereign Gifting Console**:
  - Accessible exclusively to Mohammad Azhar (`02md.azhar@gmail.com` / `ARC-A5YT`) directly inside the Profile and Pro screen.
  - **Master VIP Quick Codes**: Permanent, instant codes (`AZHAR-VIP`, `SOVEREIGN-LIFETIME`, `ARC-FOUNDER-PRO`) with 1-tap **Copy Code** and **Share via WhatsApp** pre-formatted messages.
  - **Dynamic Gift Code Generator**: On-demand generator creating verified codes (`AZHAR-XXXX`) for Lifetime, Annual (365d), or Monthly (30d) Pro access with recipient tracking notes.
  - **VIP Whitelist Management**: Directly whitelist any athlete's Email or Athlete ID (`ARC-XXXX`) to grant them instant **Lifetime Sovereign Pro** without requiring any code entry.
- **Sovereign Gift Redemption Engine**:
  - Embedded **"🎟️ Have a Founder Gift Code?"** entry card on the Pro paywall screen for non-Pro users.
  - Instant cryptographic and offline validation with celebratory unlock animation: *"👑 Sovereign Pro Granted — Gifted by Founder Mohammad Azhar"*.
  - Automatically unlocks the complete Pro suite (Water Reminders, Advanced Progress Matrix, Feats Engine, and Deep Work Analytics).

---

### **v1.3.2 — 3D Card Photo Customizer & Sovereign Founder Permanent Free Pro**
- **Interactive 3D Card Photo & Alignment Engine**:
  - Replaced static initials (`MA`) on the 3D Card with the athlete's real high-resolution photograph.
  - Added an interactive **"Adjust Card Photo (Size & Alignment)"** control panel inside the 3D Card Modal.
  - **Dynamic Zoom & Size**: Live slider from 50% to 250% with precision `[-]` / `[+]` controls.
  - **Horizontal Position**: Live slider from -120px to +120px with `[ ◀ ]` / `[ ▶ ]` directional nudges.
  - **Vertical Position**: Live slider from -120px to +120px with `[ ▲ ]` / `[ ▼ ]` directional nudges.
  - **Custom Card Upload & Reset**: Upload any photo specifically for the 3D card or 1-tap reset to profile photo.
  - Real-time WebGL canvas updates on the swinging 3D card + 100% synchronized HD PNG download badge.
- **24K Gold Sovereign Founder Strap**:
  - Exclusively for the Founder, the 3D lanyard strap is woven with 24K gold metallic thread and laser-etched: `👑 ARC PROTOCOL // SOVEREIGN CREATOR // MOHAMMAD AZHAR // 000` with dual gold-stitched borders!
- **Sovereign Founder Automatic Free Pro (Zero-Leakage Paywall)**:
  - Cryptographically bound to Mohammad Azhar (`02md.azhar@gmail.com` / `ARC-A5YT`).
  - Automatically grants Permanent Lifetime Sovereign Pro at ₹0 cost with zero payment gates.
  - Strict enforcement: All unverified or mock Pro grants for non-founders are completely revoked to Free Tier. Other users must purchase via Razorpay / UPI to unlock Pro.

---

### **v1.3.1 — Netbanking In-App Modal Dialog & Pro Availability Timeline**
- **Resolved Netbanking Fatal Crash**:
  - Replaced WebView same-instance window transport with a dedicated full-screen `popupDialog` WebView.
  - Added dedicated navigation bar with `🔒 Secure Bank Gateway` header and `✕ Cancel` dismiss action.
  - Enabled third-party cookies for seamless cross-domain bank authorization and 3DS OTP redirects.
  - Dedicated hardware back-button listener to traverse bank history or safely return without crashing.
- **Pro Availability & Expiry Engine**:
  - Displays complete Pro membership timeline across the app: **Activated On** start date, **Expiring On** end date, and live **Days Remaining** badge.
  - Integrated into the Pro Subscription Hub, Athlete Profile drawer, and Pro Features matrix.
  - Lifetime Sovereign memberships display `Permanent (Never Expires · Lifetime Sovereign Tier)`.

---

### **v1.3.0 — Water Reminder Protocol, Netbanking In-App Engine & Clean Interface**
- **Sovereign Hydration Protocol (Water Reminder in Pro)**:
  - Native background notifications via Android `AlarmManager` with device reboot resilience.
  - Fully customizable reminder intervals: 30m, 45m, 60m (default), 90m, and 120m.
  - Configurable Sleep Window (Quiet Hours): Silence notifications between set hours (e.g. 10:00 PM to 07:00 AM) so your sleep is never disturbed.
  - Pleasant and soothing custom audio notification tone (`arc_water_chime.mp3`) with gentle acoustic resonance.
  - 1-tap quick glass logging with daily midnight intake reset and real-time hydration meter.
- **Fixed Netbanking & 3DS Mobile Navigation**:
  - Eliminated external browser chooser dialogs ("Open with Chrome / Brave / Internet").
  - In-place WebView popup management routes all bank OTP, 3DS authentication, and Razorpay redirects securely inside the app.
  - Backward navigation safety prevents unexpected app exits while on bank gateways.
- **Removed Target Wake Clock**: Completely removed the wake slider from the Today dashboard for a streamlined, focused interface.
- **Protected Pro Entitlements**: Eliminated any unverified bypass buttons. Direct UPI transactions now require 12-digit UTR verification.

---

### **v1.2.0 — Live Payments & In-App Netbanking Engine**
- **In-App Netbanking & 3DS**: Bank login portals and OTP verification now load seamlessly inside the application WebView without triggering external browser prompts.
- **Native UPI Intent Interception**: Single-tap routing for Google Pay, PhonePe, Paytm, and BHIM with automatic package fallback.
- **Production Payment Integration**: Direct Razorpay Live Key (`rzp_live_...`) integration and manual UPI route to `02md.azhar@okaxis`.
- **Zero Simulation Leakage**: Completely eliminated all free bypass simulation buttons. Pro entitlements are strictly bound to verified transactions.
- **Compliance Linkage**: Connected official Netlify Edge site (`https://arcrise.netlify.app`) with full Terms, Privacy, and Refund documentation.

---

### **v1.1.0 — Luxury Porcelain Light Mode & Avatar Architecture**
- **Porcelain Light Theme**: Full light theme redesign with deep contrast, golden accents, and luxury card elevation.
- **Athlete Avatar System**: High-resolution profile picture crop and local/cloud persistence surviving device restarts.
- **Audio Soundscapes**: Synthesized Web Audio API interval chimes for Focus Timer (25/5 interval intervals).
- **Activity Rings & Radar**: Real-time concentric progress rings and category radar charts.

---

### **v1.0.0 — Sovereign Discipline OS Initial Release**
- **Core Architecture**: Daily discipline task matrix with Free Day (high-XP) and Busy Day modes.
- **Workout Routine Engine**: Calisthenics, strength, and endurance routine tracker with automatic XP accrual.
- **Macro & Calorie Calculator**: Scientific Mifflin-St Jeor formula with adaptive bulking/cutting targets.
- **Offline Guest Mode**: LocalStorage persistence with seamless account migration to Firebase Firestore.
- **Community Leaderboard**: Real-time athlete ranking and squad accountability.

---

## 📲 How to Install on Android

1. **Download the APK**: Download `Arcrise-v1.2.0-debug.apk` directly to your Android device.
2. **Allow Installation**:
   - If prompted: *"For your security, your phone is not allowed to install unknown apps from this source"*.
   - Tap **Settings** &rarr; Toggle on **Allow from this source**.
3. **Install & Launch**:
   - Tap **Install**.
   - Open **ARCRISE** and start your athletic progression.

---

*For support, feature requests, or billing inquiries, contact:*  
**ARCRISE Support Team** &bull; `arcrise.hq@gmail.com` &bull; [`https://arcrise.netlify.app`](https://arcrise.netlify.app)
