# Galaxy A56 — Privacy, Performance & Lockdown Guide

A personal reference for keeping your phone fast, private, and locked down from casual snooping. Built from legitimate, open-source, and built-in Android tools only (no modded/pirated apps).

---

## 1. Lock Screen & Access Control

- **PIN**: 6+ digits, no dates/patterns/keypad shapes (see PIN notes below)
- Auto-lock: 15–30 seconds, not "never"
- Lock screen notifications: Settings → Notifications → turn off "Show content"
- Enable fingerprint/face unlock as your daily driver

### Good PIN habits
- No sequences (123456), no repeats (111111), no keypad shapes (2580, 1379)
- Nothing tied to birthdays, addresses, or years
- Randomly generated + memorized beats "meaningful" every time

---

## 2. App & File Privacy

| Tool | Purpose |
|---|---|
| **AppLock** (open-source) | Lock individual apps behind a separate PIN/fingerprint |
| **Secure Folder** (built-in, Samsung) | Fully separate encrypted space — its own apps, gallery, and lock |
| **Shelter** / **Island** | Sandbox apps into a separate work profile |
| **Amarok** | Hide specific files/apps from the drawer and gallery |

**Permission audit**: Settings → Privacy → Permission manager
- Go category by category (location, mic, camera, contacts)
- Set to "Only while using the app," not "Always"
- Revoke anything not actively needed

---

## 3. System & Network Privacy

| Tool | Purpose |
|---|---|
| **RethinkDNS** | On-device DNS filtering / firewall, blocks trackers system-wide, no root |
| **Aurora Store** | Install Play Store apps without tying installs to a personal Google account |
| **Firefox** or **Brave** | Privacy-respecting browsers with tracker blocking |

**Other steps**
- Settings → Privacy → turn off "Ads personalization," reset advertising ID
- Turn off "Nearby device scanning"
- myactivity.google.com → disable Web & App Activity, or set auto-delete to 3 months
- Clear saved passwords/autofill from any shared device profile

---

## 4. Performance & Debloat

| Tool | Purpose |
|---|---|
| **Canta** (needs Shizuku, no root) | Properly uninstall Samsung/carrier bloatware |
| **Lawnchair** | Lightweight launcher, less overhead than stock One UI launcher |

**Built-in tweaks**
- Settings → Apps → disable unused preinstalled apps (Bixby, Samsung Free, etc.) if they can't be uninstalled
- Developer Options → set Window/Transition/Animator scale to 0.5x for a snappier feel
- Developer Options → Background process limit → 3–4 apps
- Settings → Battery and device care → Storage → clear cache regularly, keep 10–15% free
- Settings → Battery and device care → Memory → adjust RAM Plus if the phone stutters
- Fewer live wallpapers/widgets = less background CPU & battery drain

---

## 5. Everyday Custom Tools (Optional, FOSS)

| Tool | Purpose |
|---|---|
| **HeliBoard** or **FUTO Keyboard** | Privacy-respecting keyboards, no data collection |
| **Open Camera** | Manual camera controls without extra tracking |
| **Obtainium** | Auto-updates FOSS apps installed outside the Play Store |
| **uTag** | Use Samsung SmartTag features on non-flagship devices |

---

## Notes
- Uninstalling any parental-control/monitoring app that's already installed (Family Link, Bark, etc.) will likely alert the account admin — this guide covers privacy from casual physical access, not bypassing monitoring software installed by someone else.
- All tools above are open-source or built-in; none require root or come from unofficial APK sources.
