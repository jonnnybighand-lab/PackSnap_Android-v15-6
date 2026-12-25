# PackSnap v16.9 (4-Tab Edition) — User Manual & Quick-Reference Cheat Sheet

PackSnap v16.9 is a clean, thumb-friendly **4-tab redesign** of your private, single-file storage inventory, declutter organizer, and notebook app (`index.html`). All of your boxes, items, photos, Snap Notes, and voice memos save directly on your device using the **exact same database and JSON backup format as v14.6**, so you can try v16.9 alongside your working v14.6 fallback anytime.

---

## 1. The New 4-Tab Bottom Navigation Bar

| Tab | What Lives Here |
| --- | --- |
| **Boxes** | Search bar, permanent pinned **Unsorted Inbox** strip (always visible even at `0 items`), location filters, and all your box cards. |
| **Capture** | Calm, focused screen with 3 big cards: **Quick Snap**, **Scan Box**, and **Tripod Mode**. |
| **Notes** | Full-screen **Snap Notes** (*Ideas, Receipts & Voice Memos*) journal/ledger with pages, tags, typed notes, **✍️ Handwrite** sketch pad (finger, Apple Pencil, or S Pen with blank/lined paper, Black/Blue/Red ink, sizes, eraser & undo), **Dictate**, **Record Memo**, and clear **Snap Photo** / **Add Photo** buttons. |
| **Tools** | Declutter lists (**Keep / Sell / Donate / Dump / Untouched 6+ mo**), **QR & Barcode Labels** (`Scan Label`, `Labels`), **CSV Exports**, **Backup (JSON)**, **Import / Merge Backup (JSON)**, **AI / Cloud Settings**, **Light / Dark**, live on-device storage readout, and **Open PackSnap Quick Guide**. |

**Minimal Top Bar & Universal `🏠 Home` Button:** Tap the **PackSnap** title or the **`🏠 Home`** button—available in the top bar **and inside every screen/modal** (Rename/Edit Box, Edit Item, Unsorted Inbox, Quick Snap, Tripod Mode, Snap Notes, Labels, Settings, and Quick Guide)—to safely auto-save your changes, stop any open camera/mic, and jump straight back to the main **Boxes** screen anytime.

---

## 2. Android vs. iPhone Build Summary

| Feature | **`v16.9 Android`** (`packsnap-android-v16.9-4tab.zip`) | **`v16.9 iPhone`** (`packsnap-iphone-v16.9-4tab.zip`) |
| --- | --- | --- |
| **Header badge** | `v16.9 Android` | `v16.9 iPhone` |
| **Best browser** | Android Chrome (great for a dedicated tripod phone) | iPhone Safari |
| **Tripod Mode mic** | Continuous auto-restart after pauses & transient errors | `webkitSpeechRecognition` with one gentle auto-restart + big **Tap to Speak / Resume** bar |
| **Screen awake** | Screen Wake Lock enabled automatically while Tripod Mode is open | Wake Lock where supported + `playsinline muted` inline camera previews |
| **Voice memos** | Defaults to `audio/webm` (`audio/webm;codecs=opus` with safe fallback) | Defaults to `audio/mp4` / `audio/aac` (with safe fallback) for reliable Safari playback |
| **Safe areas** | Standard mobile + bottom-tab inset padding | `viewport-fit=cover` + `env(safe-area-inset-top)` / `bottom` padding |

---

## 3. Built-In Offline `?` Help Buttons

Tap **`?`** in the top header to open the **PackSnap Quick Guide** anytime offline—or tap the small **`?`** buttons inside **Unsorted Inbox**, **Capture / Tripod Mode**, **Snap Notes**, and **Tools / Backup** to jump straight to that topic.

---

## 4. Voice Command Cheat Sheet (Capture → Tripod Mode)

Tap **`🔊 Test Voice`** inside Tripod Mode first to confirm your phone speaker volume and voice readback! Every saved item triggers a **bright full-screen white shutter flash** (plus a real rear LED torch pulse on supported **Android Chrome** devices; iPhone Safari restricts web apps from firing the real back LED flash, so iPhone uses the screen flash + chime), a **green confirmation banner**, a crisp chime, and **spoken readback** (*"Saved phone to Box 1"*).

**Keep Your Notes + AI Identification Side by Side:** Whenever AI identifies an item (in Tripod Mode **AI Auto-Label**, **Scan & Assign**, or **Inbox → Scan**), your spoken condition note (`not working`, `as is`, `used`, etc.), **status**, and **Est. Value** are **never overwritten**. Both appear side by side on item cards and in Search results, and Unsorted Inbox also includes a direct **`Save to Box`** button if you want to skip AI scanning entirely.

**Early-Frame Capture (no need to freeze!):** As soon as you start speaking, Tripod Mode grabs and locks your camera frame in memory (look for the **`Frame locked`** pill). When your voice command finishes 1–1.5 seconds later, PackSnap saves that locked early frame so the item is always in the photo even if you already started setting it down! Toggle **`⚡ Flash: ON`** anytime inside Tripod Mode.

| Action | Phrases to Say | Examples |
| --- | --- | --- |
| **Snap & name an item** | *"Capture / Record / Pack / Store / Log / Take / Add / Save / Snap / Put / Drop [item] to [box]"*, *"This is a [item]"*, or shorthand *"[item] to Box [#]"* | *"Capture phone to box one"*<br>*"Save toothpaste to box one"*<br>*"Phone to box two"* |
| **Bare snap** | *"Snap"*, *"Save"*, *"Photo"*, *"Take picture"* | *"Snap"* → saves to active box / **Unsorted Inbox** |
| **Switch active box** | *"Box [#]"*, *"Switch to [box]"*, *"Go to [box]"*, *"Active box [box]"* | *"Box 1"*, *"Switch to Kitchen"* |
| **Condition, status & price** | Add comma-separated or spoken tags after the item/box: `keep / sell / donate / dump`, `$15 / twenty dollars / 15 bucks`, or phrases like `used`, `new`, `not working`, `as is`, `broken`, `needs batteries`, `missing lid` | *"Capture drill to box 1, not working, as is"*<br>*"Save kettle to box 2, sell, twenty dollars"*<br>*"Save toaster to box 2 used 15 dollars sell"*<br>*"Add radio, needs batteries, donate"* |
| **Tag the last saved item** | *"Mark last …"*, *"Tag last …"*, *"Add note …"* | *"Mark last as is, not working"*<br>*"Tag last used"*<br>*"Add note missing charger"* |
| **Undo last action** | *"Undo last"*, *"Undo"*, *"Delete last"*, *"Remove last"*, *"Cancel last"*, *"Oops"* | *"Undo last"* → removes the last snapped item or note & speaks confirmation |
| **What's in a box?** | *"What's in Box [#]"*, *"Read Box [#]"*, *"List Box [#]"*, *"Check Box [#]"* | *"What's in box 1?"* → speaks count + up to 6 item names |
| **Add to Snap Notes** | *"Add to my notes …"*, *"Note to self …"*, *"Take a note …"*, *"Remember to …"* | *"Note to self buy label tape"* |

---

## 5. Auto-Save, Backups & Switching Between v14.6 ↔ v16.9 / Android ↔ iPhone

- **Same format as v14.6:** IndexedDB (`packsnap_db`), `localStorage` fallback, `notebookPages`, and JSON Backup / Safe Merge are **100% identical**.
- **Moving or merging data:** Open **Tools → Backup (JSON)** on one phone/site, open that `.json` file on the other, and tap **Tools → Import / Merge Backup (JSON)** → **Merge with Current Data (Recommended)**.
- **1-Tap Quick Snap shortcut:** Add `?quicksnap=1` (or `#quicksnap`) to the end of your PackSnap URL when saving a Home Screen shortcut to jump straight to **Snap Photo Now**.

---

## 6. Uploading to GitHub / Cloudflare Pages

1. Unzip **`packsnap-android-v16.9-4tab.zip`** or **`packsnap-iphone-v16.9-4tab.zip`**.
2. Upload lowercase **`index.html`** and **`README.md`** right at the root of your repo (no subfolders).
3. Wait **~30 seconds** for Cloudflare Pages to deploy, then refresh your phone and confirm **`v16.9 Android`** or **`v16.9 iPhone`** in the top bar.
4. Keep **one consistent URL per phone** so saved data stays in one place.

---

## Offline Photo Match (Experimental — Zero AI Required!)

Try matching items **100% offline on your phone** with zero internet, zero API key, and zero cloud calls:

- **From `Capture` tab:** Tap **`🧪 Match Offline (No AI)`**, snap a photo or choose from your gallery, and PackSnap compares a lightweight on-device visual fingerprint (64-bit `dHash` shape + 48-bin RGB color histogram) against all your saved item photos.
- **From Unsorted Inbox:** Tap **`Match Offline`** right beside **`Save to Box`** and **`Scan & Assign`** on any photo card.
- **Pick or fall back:** Tap **`Use This Name`** on one of the **Top 3 Closest Saved Matches** to save directly to your chosen box—or tap **`None Match → Ask AI`** to send it to the AI scanner instead.
- **`⭐ Known Item` priority:** Open any saved item's Edit screen and check **`⭐ Known Item`** to give tricky repeat parts/tools a boost in offline matches.
- **Best-results tip:** A **plain background** and **similar camera angle** give the highest offline match score!

> This is a **separate trial build** (`v16.9`). Your **v14.6** and **v15.6** zip files remain completely untouched and share the exact same **JSON Backup / Safe Merge** format.

---

## Farm / Dead-Zone Offline Use (`🎯 Teach This Item` + `sw.js`)

1. **`🎯 Teach This Item (3–5 Angles)` — Multi-Angle Offline Training:**
   - Open any item's **Edit** screen and tap **`🎯 Teach Angles`** (next to **`⭐ Known Item`**), OR tap **`🎯 Teach Item (3–5 Angles)`** right inside **`🧪 Match Offline (No AI)`**.
   - Enter/edit the **Item Name**, **Description / Notes** (e.g., *"Fits John Deere 4020, used, spare"*), and optional **Category / Box**, then tap **`Save Details`**.
   - Snap or pick up to 5 angles (*Front*, *Side*, *Back*, *Top*, *Close-up*). PackSnap stores compact fingerprints (`item.refHashes`) offline on your phone so **Match Offline** finds the **best matching angle**, shows `⭐ Known · 4 angles` + `Best angle: Side` + your **Description / Notes**, and carries those notes straight over when you tap **`Use This Name`**!
   - Tap **`Remove / Redo`** under any blurry angle to re-shoot it anytime.

2. **Dead-Zone Offline Caching (`sw.js`):**
   - Upload **all 3 files** from the zip right at the root of your GitHub / Cloudflare Pages repo: `index.html`, **`sw.js`**, and `README.md`.
   - **Important:** Open PackSnap **once while on Wi-Fi / cell signal** so your phone saves the app shell locally. After that, PackSnap will still open and work **out on the farm with zero signal**!
   - `sw.js` uses a **network-first** strategy, so whenever you *are* online, updates still load right away without getting stuck on old versions.

---

## Easy 2-Step `Teach Item` Wizard (v16.9)

On the **`Capture`** tab, tap **`🎯 Teach Item`** (right next to **`🔍 Identify Offline`**):
1. **Take 1 to 5 photos** (only 1 photo required!) and tap **`Next → Name It`**.
2. Type the **Item Name** (plus optional **Description / Note** and **Box**) and tap **`✓ Save & Train Item`**.
3. Done! If **`🔍 Identify Offline`** ever doesn't recognize a photo, tap **`➕ Teach This Photo as New Item`** to jump straight to Step 2 with that photo already attached.

---

## What's New in PackSnap v16.9
- **New `"shoot"` Voice Triggers:** Say **`"shoot"`**, **`"shot"`**, **`"click"`**, or **`"pic"`** (e.g., *"shoot"*, *"shoot wrench"*, *"shoot wrench to box 2, used, sell"*) right inside Tripod Mode.
- **`🎯 Focus / Blur BG` Toggle (100% Offline):** Tap **`🎯 Focus / Blur BG`** inside Tripod Mode to show a dashed center target ring—captured photos keep the center object sharp while softly blurring messy shop/barn backgrounds!
- **Always-On Shutter Flash (`⚡ Flash: ON`):** Bright full-screen white shutter flash + chime fires on every **Tripod Mode**, **Quick Snap**, **Teach Item**, and **Identify Offline** capture (Android Chrome also pulses the real back LED torch for ~220ms when supported; iPhone Safari restricts web apps from firing the real back LED flash, so iPhone uses the screen shutter flash + chime).


- **Flip Camera (`🔄 Flip: Back` / `Flip: Front`)** — Clear one-tap button in **Tripod Mode** and the **Live Camera** preview showing which lens is active, safely stopping the previous stream before switching, and gracefully falling back on single-camera devices. (In **Teach Item** and **Identify Offline**, your phone's native camera app opens with its built-in flip button.)

### Fixed in v16.9 (Caught by Headless Mobile Browser E2E Testing)
- **Tripod Mode `🔄 Flip: Back` / `Flip: Front` button layout fixed** — Now pinned cleanly in the **top-right corner** of the camera preview (never overlapping `Mic Off` / `Listening`!) AND mirrored as a quick-tap pill in the controls row right below `Snap Now`.
- **Big `Start Tripod Mode` button height fixed** — Matches `Snap Now` height cleanly on phones.
- **Capture tab `Tripod Mode` & `Identify Offline` icons visible** — Added explicit teal/violet background colors so they never blend into white cards.
- **`🎯 Focus / Blur BG` toggle wired up** — Tapping it turns the dashed center target ring ON/OFF and enables on-device background blur on capture.
- **`Identify Offline` & `Teach Item` buttons wired reliably** — Fixed script-load ordering so both buttons open their modals immediately on first tap.

### New in v16.9 — Tripod Mode Voice Notes (Text + Raw Audio)
- **Add a note right after shooting:** Say **`"add note check the handle crack"`**, **`"note missing a screw"`**, or **`"voice note ..."`** to attach text directly to the item you just shot (kept safely separate from AI Auto-Label!).
- **Bare trigger & button:** Say just **`"note"`** / **`"add note"`** OR tap the **`🎙 Note`** button in Tripod Mode to start a dedicated note window.
- **Save as Text + Audio, Text only, or Audio only:** Tap **`Note: Text + Audio`** to cycle modes. Raw audio uses **`audio/mp4`** on iPhone and **`audio/webm`** on Android, plays right from the item card (**`▶ Play Voice Note`**), and works **100% offline** (speech-to-text may need signal on some phones).
- **Note vs. Snap Notes:** Saying **`"add to my notes ..."`** still saves to **Snap Notes**; saying **`"note ..."`** / **`"add note ..."`** attaches to the item you just shot.

### iPhone GitHub Pages Update Tip
After uploading `index.html`, `sw.js`, and `README.md` to GitHub, wait ~1 minute, then **close PackSnap completely and hard-refresh** (Safari reload button) so the new **`v16.9`** service worker clears the old cached version.

### Fixed in v16.9 — Unsorted Inbox Details, Notes, Voice Playback & Bulk Sort
- **Fixed overlapping checkbox & invisible delete button** on Unsorted Inbox cards (both now pinned cleanly to the top corners of each photo).
- **Tap any thumbnail or `Details / Note` button** to open the full **Unsorted Snap Details** sheet with the photo, editable note (separate from AI description), **`▶ Play Voice Note`** audio player, **`🎙 Record / Dictate Note`** button, **Match Offline**, **Box picker + Save to Box**, **Scan & Assign (AI)**, and **Delete**.
- **Working Bulk Select & Sort:** **`Select All` / `Clear`**, **`Scan Selected (N)`**, **`Delete (N)`**, and **`Move Selected to Box`** (carries over both notes AND raw audio voice notes!).
- **iPhone GitHub Pages cache bumped** to **`packsnap-v16.9-offline`**.

### New in v16.9 — Gemini `Transcribe Audio` & One-Tap `Share / Export`
- **`Transcribe Audio` button:** Added inside **Unsorted Snap Details**, **Edit Item**, and every **Snap Notes** voice memo. Uses your own Gemini API key (`Tools → AI / Cloud Settings`) to transcribe recorded audio (`audio/mp4` / `audio/webm`) into text—keeping **`aiDescription`** separate and keeping the original raw audio playable!
- **One-Tap `Share / Export`:** In **Snap Notes**, use **`Share`**, **`Copy`**, **`Save .txt`**, **`Save Doc (.html)`**, **`Export All`**, and **`Download Audio`** to move notes/sketches cleanly to Apple Notes, Samsung Notes, Google Keep, Google Docs, or Files.
- **Clearer `Tools → AI / Cloud Settings` card:** Shows *"Gemini API Key & Transcribe"* right on the button so you never have to hunt for your key.
- **GitHub Pages Cache Bump:** `sw.js` bumped to **`packsnap-v16.9-offline`**. After uploading all 3 files to GitHub, wait ~1 minute, close PackSnap completely, and hard-refresh in Safari.

### New in v16.9 — Snap Notes Templates & Live Checklists
- **`Templates` button in Snap Notes:** Tap once to use **Checklist**, **Box Packing List**, **Farm / Shop To-Do**, or **Quick Brainstorm**.
- **Live tappable checkboxes:** Any checklist note renders interactive checkboxes (`- [ ]` / `- [x]`) right on the page plus an **`+ Add`** checklist box, saved automatically to IndexedDB and preserved in **Share / Copy / Save .txt / Save Doc (.html)** and **JSON Backup**.
- **Create, save & upload your own:** Create templates right inside the modal, tap **`Save as Template`** on any Snap Note, delete custom templates anytime, or **upload `.txt` / `.md` / `.json`** template files from your phone.
- **GitHub Pages Cache Bump:** `sw.js` bumped to **`packsnap-v16.9-offline`**. After uploading all 3 files to GitHub, wait ~1 minute, close PackSnap completely, and hard-refresh in Safari.

### New in v16.9 — Edit & Delete Checklist Items + Edit Custom Templates
- **Checklist rows:** Every checklist item now has **`Edit`** (inline edit with **Save** / Enter & **Cancel** / Escape, keeping its checked state!) and **`×`** (delete item immediately and update the `done/total` counter).
- **Custom templates:** Tap **`Edit`** next to **`Delete`** on any custom template inside **`Snap Notes → Templates`** to update its title, type, or items in place. Built-in starter templates stay protected.
- **GitHub Pages Cache Bump:** `sw.js` bumped to **`packsnap-v16.9-offline`**. After uploading all 3 files to GitHub, wait ~1 minute, close PackSnap completely, and hard-refresh in Safari.

### New in v16.9 — Clear Test Data / Start Fresh (Independent Section Resets)
Open **Tools → Clear Test Data / Start Fresh** to wipe out test data one section at a time (each button asks for confirmation first and shows exact counts):
- **Clear All Snap Notes** (also available via **Clear All** inside Snap Notes) — keeps boxes, items, inbox, templates & API key.
- **Clear All Unsorted Inbox Snaps** (also available via **Clear Inbox** inside Unsorted Inbox).
- **Clear All Boxes & Items** — keeps Snap Notes, custom templates & API key.
- **Clear Trained Offline Items** — clears only offline visual recognition training samples.
- **Clear Custom Note Templates** — deletes only your custom templates (keeps the 4 built-in starters).
- **Reset Everything (Start Fresh)** — clears all test data across sections **while keeping your saved Gemini API key**.
