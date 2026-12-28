# Privacy Policy for Summit Up

**Last updated: December 28, 2026** · **Version: 11**

## Overview

Summit Up ("we", "our", or "the app") is a Philippine mountains hiking journal developed by Ericson Balladares. This privacy policy explains how we collect, use, and protect your information when you use the Summit Up mobile application.

## Information We Collect

### Account Information
- **Email address** — used for account creation, authentication, and password recovery
- **Username** — required during registration, used for identification and login
- **Display name** — optional, set by you in your profile
- **Home region** — optional, set by you in your profile
- **Home province** — optional, set by you in your profile
- **Mother mountain** — optional, your first mountain climbed. The mountain may be auto-detected from your earliest hike log or chosen manually
- **Mother mountain year** — optional, the year you first hiked your mother mountain. Manual entry only (never auto-derived from hike logs); range 1950 to the current year
- **Profile bio** — optional, up to 150 characters, set by you in your profile
- **Profile photo** — optional, uploaded by you
- **Avatar frame** — optional milestone ring (`avatar_frame`) selected from frames you have unlocked; shown around your avatar on profiles and friend leaderboards
- **Public profile setting** — your choice to make your profile visible to other users (off by default)
- **App runtime metadata** — your current app version (`app_version`), OTA update identifier (`ota_update_id`), and last-seen timestamp (`app_version_seen_at`) to help us verify release rollout health and prompt upgrades cleanly

### Hiking Activity Data
- **Hike logs** — date, duration (including optional actual time on trail), weather, companions (including tagged friends' usernames), privacy setting (Only Me, Friends, or Public), photos (up to 3, auto-compressed) with optional per-photo captions (≤200 characters), notes, personal tags, optional difficulty rating (1–9), optional conditions vote (good/not ideal), optional hike type (DIY/Tour/Hybrid), optional cost (₱), and optional **Summit Voice Postcard** audio attachment you enter when logging a hike (including single logs, Bulk Log entries, and chain hikes such as twin, trilogy, traverse, or merged same-day climbs). For chain hikes, each mountain can have its own difficulty rating and conditions vote.
- **Summit Voice Postcards** — optional 15–30 second ambient summit audio clips you record when you tap the record button on a hike log. Stored in the `hike-voice-notes` Supabase Storage bucket (2 MB max, audio MIME allowlist) and governed by that hike log's privacy setting. Deleting a hike permanently or removing its voice note deletes the audio file from storage.
- **30-Day Soft-Delete Trash ("Recently Deleted")** — when you delete a hike log, it is marked with a `deleted_at` timestamp and moved to your private Recently Deleted trash for up to 30 days so you can restore it accidentally deleted climbs. Soft-deleted hikes are immediately hidden from your profile, stats, leaderboards, and all other users. You can permanently delete individual items or empty trash at any time, and expired items (along with their attached photos and voice notes) are permanently purged after 30 days.
- **Sealed Summit Time Capsules** — optional private "Note to Future Self" (≤200 characters) attached to a hike log (`hike_time_capsules`), locked until 1 year after the hike date or until you log a return climb on the same peak. Strictly owner-only and never visible to other users.
- **Companion photos** — when you are tagged as a companion on another user's hike, you can add up to 3 photos to your companion record. If the hike owner removes you as a companion, your companion hike is converted to a standalone hike log (preserving your photos). If you untag yourself, your companion hikes record is deleted (including your photos).
- **Planned hikes & Group Hikes** — future hike dates, notes, privacy setting, and mountain selections you create. For **Group Hikes** (`group_hike_participants`), we also store the organizer ID, invited/accepted participant user IDs, RSVP status, and each participant's independent packing checklist. Participants log their own completed hike independently; organizers can transfer ownership or cancel the group hike.
- **Packing checklists** — items you add to planned hike or group hike checklists, and reusable checklist templates you create (up to 3).
- **Virtual Gear Closet** — optional personal gear inventory (`gear_closet_items`: item name, category, weight in grams, notes) used to calculate base/pack weight. Strictly private to your account.
- **Digital Summit Register** — optional short summit logbook entries (`summit_register_entries`) signed on mountains you have climbed, displayed publicly on that mountain's detail page with your username/display name and summit date.
- **Companion hike invites** — when another user tags your @username as a companion, we store a link between their hike and your account. You can accept (adds to your hike history) or reject (removes the link). You can untag yourself at any time.
- **Trail reports** — mountain information you submit for review (name, location, coordinates, difficulty, trail class, classification, description, days required, trails, notes).
- **Trail suggestions** — new trail or trail edit suggestions you submit for existing mountains.
- **Corrections** — suggestions you submit to correct existing mountain data.
- **Feedback** — feature requests and bug reports you submit (title, description).
- **Bucket list** — mountains you save to your bucket list (`bucket_list`: mountain ID, date added, optional `priority` 1–3, and optional `target_month`). Your bucket list is strictly private and not visible to other users.
- **Mountain tag votes** — when you vote for a community tag on a mountain (e.g., "Day Hike Friendly", "Has Ropes", "Kid Friendly"), we store your user ID, the mountain, and the tag. Your votes contribute to public aggregate counts shown on mountain detail. You can remove your vote at any time by tapping the tag again.
- **Trail condition reports & "Still Accurate" confirmations** — community trail status reports you post on a mountain or trail, and optional 1-tap **"Still Accurate"** verifications (`trail_report_confirmations`) storing your user ID, the report ID, and timestamp so hikers know when trail conditions were last confirmed.
- **Conditions vote** — when logging or editing a hike, you can optionally vote whether conditions were good for that month. This is stored as a boolean on your hike log (per mountain for chain hikes). Your vote contributes to the community "Best Months" heatmap shown on the mountain detail page. Individual votes are not attributed — only aggregate counts are displayed.
- **Hike reactions** — you can react to hike detail posts with emoji reactions (fire, heart, strong, mountain). Your user ID is stored with the reaction. Reactions are visible to anyone who can view the hike. You can remove your reaction at any time.
- **Hike cost** — optional expense amount (₱) stored on your hike log. Individual cost is visible only to you on your hike detail. Anonymous aggregate average cost per hike type (DIY/Tour/Hybrid) is shown on the mountain detail page.
- **Hike type** — optional classification (DIY/Tour/Hybrid) stored on your hike log. Anonymous aggregate type distribution is shown on the mountain detail page.

### Social Data
- **Friend connections** — when you send or accept a friend request, we store the connection between your account and the other user's account
- **Friend request status** — pending, accepted, or declined
- **Activity status** — a timestamp of when you last opened the app is stored to show "Online" or "Last seen X ago" to your friends and public profile viewers. This is reciprocal: you only see activity status for friends who have also enabled it. You can disable this in Settings. No location or device information is collected — only the timestamp.
- **User reports** — when you report another user (for harassment, spam, fake profile, inappropriate content, or other reasons), we store your user ID, the reported user's ID, the reason category, an optional description you write, and a timestamp. Reports are visible only to the administrator and appointed reviewers, who may dismiss, warn, or ban the reported account. You can report the same user only once; submitting again returns an "already reported" notice.
- **Global announcements** — the administrator may send broadcast messages (feature announcements, service notices) that are delivered to every non-banned user as a notification. We store the message text and the sender's user ID; each recipient's read-status is tracked in their own notification record (see Push Notification Data).

### Push Notification Data
- **FCM push tokens** — Firebase Cloud Messaging tokens stored per device to deliver notifications
- **Notification preferences** — per-category push notification preferences (Social, Companions, Reminders, Anniversaries, Submissions, Announcements) toggleable in Settings
- **Notification records** — notification history including type (friend request, companion invite, group hike invite, feedback, submission review, announcements), timestamp, and read status. You can clear read notifications in 1 tap (`clear_read_notifications`) and records are automatically deleted after 30 days
- Push tokens are refreshed on every app launch and deleted when you sign out or disable push notifications in Settings
- Notifications are sent via Expo Push API and Firebase Cloud Messaging — no personal data is sent with the push delivery itself beyond the notification ID and deep-link

### Device-Only Features & Permissions (Never Uploaded Unless You Choose to Log/Sync)
- **Camera (`CAMERA`) — Live Summit Stamp Camera, AR Peak Finder & Trail Meet QR** —
  - **Live Summit Stamp Camera** (`app/summit-camera.tsx`) uses your camera to capture summit photos stamped locally with live altitude, GPS coordinates, peak name, and timestamp. Photos are saved to your gallery (write-only) or uploaded to Supabase Storage **only** if you explicitly attach them to a hike log. Camera audio recording is disabled (`recordAudioAndroid: false`).
  - **AR Peak Finder** (`app/peak-finder.tsx`) and **Trail Meet QR Scanner** process camera frames entirely on your device and never record, store, or transmit live viewfinder video. When you choose "Upload QR from Photos," only the single image you select is decoded locally on-device and is never uploaded. Optional "AR Snapshot" images are generated locally and saved or shared only when you explicitly tap save/share.
- **Microphone (`RECORD_AUDIO`) — Summit Voice Postcards** — requested only when you tap record to capture a 15–30 second Summit Voice Postcard on a hike log. Audio is never recorded in the background, never captured by the camera, and only uploaded to Supabase Storage (`hike-voice-notes`) when you save/attach the clip to your hike log (subject to your hike's privacy setting).
- **Device Location & Motion/Barometric Sensors (GPS, Barometer, Magnetometer, Accelerometer)** — used locally on-device for *Mountains Near Me*, *3D Topo Map* ("Locate me"), *AR Peak Finder*, *Barometric Altimeter* (QNH calibration & storm-drop alerts), *Offline Return-to-Camp Compass*, *Live Daylight Countdown*, *SOS Rescue* auto-GPS coordinates (inserted only into SMS/Share messages that you explicitly send), and **Active Climb `<150m` Summit Arrival Auto-Detection** during user-started Active Climb sessions. Location and sensor data are processed foreground/session-only, are **never** background-tracked outside an Active Climb session you start, and are **never** transmitted to or stored on Summit Up servers.
- **Calendar (`READ_CALENDAR` / `WRITE_CALENDAR`)** — optional permission requested only when you tap 1-tap or batch "Add to Calendar" on Planned Hikes or Group Hikes to write hike events and permit reminders to your device's local calendar. Summit Up never reads, indexes, or uploads your existing calendar events.
- **Local Notifications & Active Climb Ongoing Notification (`POST_NOTIFICATIONS`)** — while you run an Active Climb session, Summit Up displays a local ongoing lock-screen status notification (elapsed time, altitude, target peak) that stays strictly on your device and clears as soon as you stop the climb.
- **On-Device Local Databases & Storage (`expo-sqlite` & `AsyncStorage`)** — never uploaded unless you explicitly log or sync a hike:
  - **SQLite Offline Field Waypoints** (`fieldWaypointsDb`): personal trail markers (`Water`, `Camp`, `Junction`, `Signal`, `Hazard`, `Jump-off`) with GPS coordinates and notes stored strictly in a local SQLite database on your device.
  - **SQLite Offline Hike Sync Queue**: queued hikes logged with zero cell signal are stored locally in SQLite and synced to your Supabase account only when connectivity returns.
  - **AsyncStorage Local Preferences & Drafts**: auto-saved hike log and trail-report drafts, **Offline Checkpoint Split Timer** splits, user preferences (default hike privacy, default hike type, Metric/Imperial units, display density, customizable profile dashboard sections, font preset, theme, dynamic app icon), Recently Viewed Peaks, imported `.gpx`/`.kml` trail routes, Emergency Check-In Contacts (up to 3), Annual Peak Goal, Scratch-Off PH Foil Map progress, First-Run Feature Tour state, and local snapshots for the 5 Android Home-Screen Widgets (*Next Planned Hike*, *Yearly Summit Goal*, *PH Province Progress*, *Summit Quick Bar*, *PH Summit Mini Map*).
- **Hardware Volume-Key Rain Mode & Android Quick Settings Tile** — when you opt into **Rain Mode** during an Active Climb session, hardware Volume Up/Down presses are intercepted **locally in memory only** (`VolumeKeyModule`) to drop an offline field waypoint without waking wet touchscreens; key events are never logged, stored, or transmitted. The **Android Quick Settings Tile** (`SummitUpTileService`) simply opens the Barometric Altimeter / SOS screen via an internal deep link (`summitup://altimeter?source=qs_tile`) and collects no data.
- **On-Device MP4 Video Encoding** — exporting an Animated Journey Replay MP4 Reel runs **100% locally on your device** using Android's native `MediaCodec` and `MediaMuxer` (`JourneyReelEncoderModule`). No video frames or rendered reels are uploaded to our servers; the final MP4 is shared or saved only when you explicitly choose.
- **Saving Shareable Cards to Photos (Write-Only)** — when you tap "Save" on a Story Card, Trail Passport, Yearly Recap, Summit Map, Trip Brief PNG, Province Share Card, Summit Stamp Photo, or AR Snapshot, Summit Up writes only that generated image to your device's photo gallery. Summit Up blocks broad photo-library read permissions (`READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_MEDIA_AUDIO`) and cannot scan or read your photo gallery.
- **Offline Topo Map Cache** — cached OpenTopoMap regional/peak contour tiles are stored locally inside MapLibre's on-device SQLite tile cache.

### Automatically Collected Data
- We do **not** collect advertising IDs, device fingerprints, background location data, or third-party behavioral analytics
- We use **Sentry** strictly for automated crash/error diagnostics (see Third-Party Services below) and **FCM tokens** strictly for push notification delivery
- We do **not** use third-party tracking or advertising SDKs

## How We Use Your Information

Your data is used solely to provide the app's functionality:
- **Authentication** — to sign you in (via email or username) and secure your account
- **Hike logging & history management** — to store and display your hiking history, immutable hike numbers, statistics, Bulk Log entries, merged same-day chains, CSV exports, and 30-day Recently Deleted trash recovery
- **Planning & Group Hikes** — to save and show your planned hikes, countdowns, Trip Brief PNG cards, optional calendar exports, and shared group hike rosters
- **Trail reports, trail suggestions, corrections & confirmations** — to allow you to contribute mountain/trail data and confirm live trail conditions for the community
- **Profile & personalization** — to personalize your experience within the app, including themes, units, density, dashboard sections, fonts, and selectable milestone avatar frames
- **Public profiles** — if you opt in, to display your username, display name, avatar, avatar frame, bio, hiking stats (hike count, mountains, provinces, regions, summit metres), Dynamic Profile Skyline backdrop, most visited mountains, your mother mountain (and the year you first hiked it, if set), interactive province heatmap & province breakdown, PH Quests progress, and derived insights (Hike DNA, Hiker Crest, Elevation vs. Difficulty scatter, Chronological Milestones Timeline strictly from visible dated hikes, Personal Records, Trail Match compatibility, and Barkada Coverage Map computed strictly from your visible hikes and public peak roster) to other users. Private hike dates and private logs are **never** leaked. Your email, home region, and home province are **never** shown to other users.
- **User search** — to allow other users to find your profile by username or display name, only if you have enabled your public profile
- **Friend system** — to allow you to connect with other hikers. Friends can view each other's profiles even if not set to public. Friend connections are visible only to the two users involved.
- **Friend tagging** — you can only tag accepted friends as companions in a hike log. Their @username is stored as part of your hike data. A companion hike invite is sent to the tagged user. Non-friends cannot be tagged.
- **Companion photos** — when you are tagged as a companion, you can add up to 3 photos to your companion record of that hike. These photos are auto-resized and compressed before storage. Companion photos are visible to the hike owner and to you (the companion) on the hike detail screen. If you untag yourself, your companion hikes record and all associated photos are permanently deleted. If the hike owner removes you, your companion record is converted to a standalone hike log so you retain your record and photos of that hike with privacy set to Friends.
- **Per-hike privacy** — each hike and planned hike has a privacy setting (Only Me, Friends, Public). This controls who can see the hike (and any attached photos or voice postcard) when viewing your profile. Default is Friends (configurable in Settings → Preferences).
- **Companion access exception** — when you tag a friend as a companion on a hike log, that friend can read the hike's content (mountain, date, photos, notes) regardless of your privacy setting, including "Only Me." This is necessary so your companions can see the hike they were on. Removing the companion (or having them untag themselves) revokes that access immediately.
- **Planned hike visibility** — your upcoming planned hikes may be visible to friends or the public based on each plan's privacy setting, so friends or other hikers can see where you're headed next
- **Hike photos & voice postcards** — photos (auto-resized/compressed to 1200px JPEG) and optional Summit Voice Postcards (≤2 MB audio) attached to hike logs are stored in Supabase Storage and follow the hike's privacy setting. Permanently deleting a hike or removing an attachment removes the file from storage.
- **Packing checklists & Gear Closet** — to help you prepare for planned/group hikes and track pack weight. Checklists are transferred to your completed hike record for reference.
- **Feedback** — feature requests and bug reports you submit are stored with your user ID, title, description, and submission date. Only you and the app administrator can view your submissions. The administrator may add response notes visible to you.
- **Fingerprint login** — if you enable fingerprint login, your biometric data is processed **entirely on your device** by the operating system. We never receive, transmit, or store your fingerprint or biometric data. A lock preference flag is stored securely on your device using the operating system's secure keychain (Android Keystore / iOS Keychain). If multiple accounts are used on the same device, each account's fingerprint preference is stored independently — enabling fingerprint on one account does not affect another.
- **Account suspension** — if an administrator determines that your account violates our terms, your account may be suspended. When suspended, you will see a notification upon opening the app and be signed out. You may contact us to appeal.
- **Email changes** — when you change your email, a one-time verification code is sent to the new email address to confirm the change.
- **Map, Story Card & MP4 Reel sharing** — you can save or share your Summit Map, Hike Story Cards, Trail Passport, Boarding Pass, Trip Brief, Province Share Card, Hiking Bingo, Yearly Recap, or Journey Replay MP4 Reel. Images and MP4 reels are generated 100% locally on your device and either routed through your device's share sheet or written (write-only) to your photo gallery when you explicitly tap Save. Summit Up blocks photo-gallery read permissions and never scans your photos, and no data is sent to our servers during export.
- **Bucket list** — to save mountains you want to climb (with optional priority and target month). Your bucket list is private and only visible to you.
- **Community Stats** — the app displays aggregated, anonymous hiking statistics (most hiked mountains, popular provinces, regions, monthly activity, hiking level distribution, how-we-hike breakdown, and top contributor leaderboard). Individual private hike data is never exposed.
- **Network status** — the app detects whether your device is online or offline to display a notification and queue offline hikes. No data is sent or collected during this check.
- **Push notifications** — when you have push notifications enabled, your FCM device token is stored and used to deliver notifications about friend requests, companion hikes, group hike invites, feedback responses, and submission reviews according to your per-category preferences. Notifications are managed through Expo Push and Firebase Cloud Messaging services. The notification service only receives the notification type, content, and deep-link destination — your personal data is not transmitted in the push delivery itself.
- **App updates** — the app checks for over-the-air updates on launch and resume by contacting Expo's update servers (u.expo.dev), checks our `app_config` version table on Supabase for major Play Store releases, and uses Google Play In-App Updates on Android.
- **In-app reviews** — after milestone summits, the app may invoke Google Play's native In-App Review prompt on Android. Whether you submit a review is handled directly by Google Play; Summit Up never receives your rating or review text.

We do **not** use your data for advertising, marketing, profiling, or any purpose other than operating the app.

## Profile Visibility

Your profile is **private by default**. There are three levels of visibility:

### Public (opt-in)
Anyone can find and view your profile.

### Friends Only
If your profile is private, only accepted friends can view it.

### Private (default)
Only you can see your profile. Others see a "This profile is private" message with an option to send a friend request.

| Information | Public | Friends | Private |
|---|---|---|---|
| Username | Yes | Yes | Never |
| Display name | Yes | Yes | Never |
| Profile bio | Yes | Yes | Never |
| Profile photo & avatar frame | Yes | Yes | Never |
| Hike count, mountains, provinces, regions | Yes | Yes | Never |
| Most visited mountains & skyline | Yes | Yes | Never |
| Interactive province heatmap & breakdown | Yes | Yes | Never |
| Mother mountain | Yes | Yes | Never |
| Email address | **Never** | **Never** | **Never** |
| Home region | **Never** | **Never** | **Never** |
| Home province | **Never** | **Never** | **Never** |
| Hikes set to "Public" (incl. photos & voice postcards) | Yes | Yes | Never |
| Hikes set to "Friends" (incl. photos & voice postcards) | Never | Yes | Never |
| Hikes set to "Only Me" | **Never** | **Never** | Tagged companions only |
| Soft-deleted hikes (Recently Deleted trash) | **Never** | **Never** | **Never** (only you) |
| Sealed Summit Time Capsules | **Never** | **Never** | **Never** (only you) |
| Virtual Gear Closet & Bucket List (incl. priority/target month) | **Never** | **Never** | **Never** (only you) |
| Planned hikes set to "Public" | Yes | Yes | Never |
| Planned hikes set to "Friends" | Never | Yes | Never |
| Planned hikes set to "Only Me" | **Never** | **Never** | **Never** |
| Group hike rosters | Participants & organizer | Participants & organizer | Participants & organizer |
| Submissions (reports, corrections, trails) | **Never** | **Never** | **Never** |
| Digital Summit Register entries | Public | Public | Public |
| Trail report "Still Accurate" confirmations | Public (aggregate/verifier) | Public (aggregate/verifier) | Public (aggregate/verifier) |
| Mountain tag votes | Public (aggregate counts) | Public (aggregate counts) | Public (aggregate counts) |
| Difficulty rating (on hike logs) | Follows hike privacy | Follows hike privacy | Follows hike privacy |
| Conditions vote (on hike logs) | Public (aggregate only) | Public (aggregate only) | Public (aggregate only) |
| Hike reactions | Follows hike privacy | Follows hike privacy | Follows hike privacy |
| Hike cost | **Only you** | **Only you** | **Only you** |
| Hike cost (aggregate per mountain) | Public (anonymous avg) | Public (anonymous avg) | Public (anonymous avg) |
| Hike type (DIY/Tour/Hybrid) | Public (aggregate only) | Public (aggregate only) | Public (aggregate only) |

You can toggle your public profile on or off at any time from the Profile edit screen. You can unfriend any user at any time.

## Data Storage and Security

- All cloud data is stored on **Supabase** (hosted on AWS), a cloud database platform
- Data is transmitted over **HTTPS** (encrypted in transit)
- Data is stored in a **password-protected database** with Row Level Security (RLS) policies on all tables, ensuring users can only access their own data (unless they opt into a public profile or have an accepted friendship, in which case only the data described above is visible)
- Friend connections are protected by RLS — only the two users in a friendship can view, modify, or delete it
- Hike privacy and soft-delete filters (`deleted_at IS NULL`) are enforced at the database level — private, friends-only, and trashed hikes are not accessible to unauthorized users even via direct database queries
- Role changes (e.g., user to admin) and server-owned profile counters are protected by database triggers — only administrators can modify user roles
- Profile photos and hike photos are stored in **Supabase Storage** (`avatars`, `hike-photos`, 5 MB cap, JPEG / PNG / WebP only); Summit Voice Postcards are stored in the `hike-voice-notes` bucket (2 MB cap, audio MIME allowlist). Access controls restrict uploads and deletions to the owner.
- Usernames are validated for format (lowercase, 3–20 characters, alphanumeric and underscores) and uniqueness
- Search input is sanitized to prevent injection attacks (allowlist filtering and wildcard escaping)
- **Fuzzy search** — mountain names and usernames are indexed for typo-tolerant search using standard PostgreSQL trigram similarity. No additional data is collected for this; only the normalized text of the same fields you already provide (name, username) is indexed
- **Admin audit log** — every administrative action (role changes, bans, content-flag resolutions, remote config updates) is automatically recorded with actor, action, target, and timestamp, visible only to administrators. This is a safeguard against misuse of admin tools and is not used for any other purpose
- Public profile stats (hike counts, province/region counts) are computed server-side via secure database functions — other users cannot access your individual private hike logs
- Theme preferences, unit/density/dashboard preferences, offline field waypoints, drafts, split timers, welcome modal state, and fingerprint login preference are stored locally on your device via SQLite, AsyncStorage, and SecureStore
- **Biometric data** (fingerprint) is processed entirely by the device operating system and **never** transmitted to our servers
- The app contacts **Expo's update servers** (u.expo.dev) on launch to check for app updates. Only the app version and update channel are sent — no personal data, device identifiers, or location data is transmitted

## Third-Party Services

The app contacts the following third-party services during normal operation. None of these services receive your email, username, hike data, or any other personal information unless explicitly noted.

- **Supabase** (AWS-hosted) — primary database and file storage. All personal data is stored here under Row Level Security policies.
- **Expo Push + Firebase Cloud Messaging (FCM)** — push notification delivery. Receives your device's cryptographic push token and the notification payload (type, title, body, deep-link). No personal data is transmitted in the push payload.
- **Expo Updates (u.expo.dev)** — over-the-air update server, contacted on app launch. Receives only the app version and update channel.
- **Resend (summit-up.com domain)** — transactional email provider (email confirmation, password reset, email change OTP). Receives the recipient email address and template content only.
- **Open-Meteo (open-meteo.com)** — free weather API, contacted when you view a mountain's detail screen to fetch a 7-day forecast (including sunrise/sea-of-clouds meteorological inputs). Receives the mountain's latitude and longitude (the mountain's coordinates, not your device location). No account, user identifier, or personal data is sent. No API key required.
- **OpenTopoMap (`tile.opentopomap.org`), Esri (`server.arcgisonline.com`), and OpenFreeMap (`tiles.openfreemap.org`)** — contacted when you open the *3D Topo Map* or download an offline contour region to fetch public map raster tiles and font glyphs. Standard map tile requests (zoom/x/y coordinates) are sent directly from your device; no Summit Up account info or personal data is included.
- **Google Play Services (In-App Updates & In-App Review)** — native Android Play Core APIs used to check for Play Store app updates and present optional store review dialogs, governed by Google's Privacy Policy.
- **Ko-fi and GCash** — optional donation links under Settings. Tapping these opens the external app or browser. No user data is transmitted to Ko-fi or GCash by Summit Up; any data collected by those services is governed by their own privacy policies.
- **Sentry (sentry.io)** — automated error and crash monitoring. Receives the error message, anonymized stack trace (de-obfuscated using build-time ProGuard/R8 mapping files for release builds), breadcrumbs (last ~50 actions such as screen transitions, taps, and network calls), your user ID, app version, update ID, and OS/device class. Used only to detect and diagnose bugs. Sensitive strings (passwords, tokens, emails, authorization headers) are scrubbed before sending; no PII, hike data, photos, voice clips, or personal messages are transmitted. Sentry retains events for 30 days on the free tier.

We do **not** use any behavioral analytics, advertising, fingerprinting, or cross-app tracking SDKs.

## Content Moderation

To keep the community safe and the app free from spam, certain free-text fields you write are automatically scanned at the database for patterns that commonly indicate solicitation or spam. The scanned fields are:

- **Profile bio** (up to 150 characters)
- **Hike notes** (up to 1000 characters)
- **Trail report name + description** (your submitted mountain proposals)

The scan looks for: URLs and naked domains, phone numbers (Philippine mobile format + common groupings), known spam keywords (e.g. "click here", "telegram", "whatsapp", "crypto", "bitcoin", "forex", "onlyfans", "buy now"), 5+ repeated characters, and 20+ character text that is ≥70% uppercase. The scan runs **on our database, not on our servers or on third parties** — no content leaves the database for moderation purposes.

**What happens when content is flagged:**

- The content is still saved; flagging does not block you from posting.
- A flag record is created containing: your user ID, the flagged text, the detected signals, and a timestamp. Duplicate flags (same text already pending for the same user) are skipped.
- The administrator (and any appointed reviewers) can see the flag in the admin Content Flags queue and take one of three actions:
  - **Dismiss** — no further action, flag marked resolved
  - **Clear content** — the flagged text is cleared (bio → null, notes → null, trail report description → null; the trail report name is preserved because admin still needs to review the submission). The original content is not retained after clearing.
  - **Ban** — sets your account as banned (same as a user-reported ban; you can contact us to appeal)
- You can see the flags on your own content via Supabase RLS — the admin UI for user-facing flag visibility is planned but not yet built.

**Admin audit trail.** Every administrator action on your account (role change, ban, flag resolution) is recorded in an admin audit log visible only to administrators. This provides accountability and allows us to investigate any misuse of administrative tools.

**Bypass note.** The client app warns you in advance when your input trips a signal, so legitimate content (e.g., a casual mention of Instagram or Telegram) can be reviewed by you before saving. The database-level scan is authoritative and cannot be bypassed by using a modified client or direct API calls.

## Data Sharing

We do **not** sell, rent, trade, or share your personal data with any third parties.

Your data is only accessible to:
- **You** — through the app
- **Your friends** — accepted friends can view your profile information as described in the Profile Visibility section, even if your profile is not set to public
- **Other users** — only if you enable your public profile, and only the information listed in the Profile Visibility section above
- **The developer and appointed reviewers** — for technical support, trail report review, trail suggestion review, and correction review only. Reviewers are trusted users appointed by the administrator who can view and act on submissions but cannot access your email, personal settings, or private data beyond what is included in the submission itself
- **Administrator visibility** — the app administrator can view all profiles (including private ones) and all hike/plan data regardless of privacy settings, for moderation purposes (e.g. investigating reports, verifying ban reasons). The administrator can also remove mountain entries when necessary (e.g. duplicate or invalid data), which permanently deletes the mountain and all associated hike logs, planned hikes, and trails

## Your Rights

You have the right to:
- **Access** your data through the app at any time
- **Edit** your profile, hike logs, planned hikes, bucket list priorities, username, and pending submissions (trail reports, corrections, trail suggestions)
- **Control visibility** — toggle your public profile on or off at any time
- **Manage friends** — send, accept, decline, or cancel friend requests; unfriend users at any time
- **Manage companion & group hike invites** — accept or reject companion or group hike invites; untag yourself or leave a group hike at any time
- **Report another user** — from a user's profile, submit a report with a reason category (harassment, spam, fake profile, inappropriate content, other) and optional description. The administrator reviews and may dismiss, warn, or ban the reported account.
- **Delete & recover hikes** — soft-delete hike logs into Recently Deleted (30-day restore window), restore them, or permanently delete/empty trash immediately
- **Change your password** at any time from Settings
- **Change your email** with OTP verification from Settings
- **Enable/disable fingerprint login** from Settings
- **Delete your entire account** — available in Settings > Delete Account, which permanently removes all your data including hike logs (including trashed logs), planned hikes, group hike participation, checklists, gear closet, time capsules, trail reports, trail suggestions, corrections, friend connections, profile information, uploaded photos and voice postcards, and your authentication credentials
- **Export your data** — available in Settings > Privacy > Export My Data (JSON) and My Hikes CSV export. The file is generated on-demand and shared via your device's share sheet; it is not stored on our servers after generation. Full account JSON export is rate-limited to once per 24 hours per account to prevent abuse

## Data Retention

- Your data is retained as long as your account exists and the app remains operational
- **Recently Deleted hike trash** — soft-deleted hike logs are retained for up to 30 days for recovery, then permanently purged along with their storage photos and voice postcards (or immediately when you choose Permanent Delete / Empty Trash)
- **Submission retention** — approved and rejected submissions (trail reports, corrections, trail suggestions) are automatically deleted 30 days after review. Pending submissions are automatically deleted after 90 days. Aggregate submission counts (approved/rejected totals) are preserved on your profile even after the original submissions are deleted
- If the app is discontinued, all user data will be permanently deleted from our servers within 90 days of shutdown, and users will be notified in advance
- When you delete your account (or if your account is permanently suspended), all associated data is permanently removed from our servers, including hike logs, photos, voice postcards, friend connections, checklists, gear closet, time capsules, and feedback
- We do not retain backups of deleted accounts
- Local databases (offline field waypoints, offline sync queue), drafts, preferences, and widget snapshots stored on your device are cleared when you uninstall the app

## Children's Privacy

Summit Up is not directed at children under 13. We do not knowingly collect personal information from children under 13. If you believe a child has provided us with personal data, please contact us so we can delete it.

## Changes to This Policy

We may update this privacy policy from time to time. Changes will be reflected by the "Last updated" date at the top of this page. Continued use of the app after changes constitutes acceptance of the updated policy.

## Contact

If you have questions about this privacy policy or your data, contact:

**Ericson Balladares**
Email: ericsonballadares@gmail.com

## Summary

| What we collect | How we use it | Shared with other users? |
|---|---|---|
| Email address | Authentication, password recovery, login | Never |
| Username | Account identification, login | Public or friends |
| Display name | Profile display, avatar initials | Public or friends |
| Bio | Profile display | Public or friends |
| Home region & home province | Profile personalization | Never |
| Mother mountain & year | Profile display (first mountain climbed) | Public or friends |
| Profile photo & avatar frame | Profile & leaderboard display | Public or friends |
| App version & OTA update ID | Release adoption & upgrade health | Never |
| Hike logs (incl. Bulk Log & merged chains) | Store your hiking history, immutable hike number, and stats | Based on per-hike privacy setting (Public / Friends / Only Me); trashed hikes hidden from everyone |
| Summit Voice Postcards (`RECORD_AUDIO`) | Optional 15–30s audio clip attached to a hike log (2 MB cap) | Based on per-hike privacy setting |
| Sealed Summit Time Capsules | Private "Note to Future Self" unlocked after 1 year or return climb | Never (strictly owner-only) |
| Planned hikes & Group Hikes | Store future plans, rosters, and per-user checklists | Based on per-plan privacy setting / group roster |
| Virtual Gear Closet | Track personal gear inventory & pack weight | Never (private to you) |
| Digital Summit Register | Verified climber logbook entries on mountain detail | Public |
| Trail reports, suggestions & corrections | Community mountain data (reviewed before publishing) | Never |
| Trail report confirmations | 1-tap "Still Accurate" verification on public trail condition updates | Public |
| Friend connections & activity status | Connect with other hikers & show online/last seen (if enabled) | Between friends / public viewers (if enabled) |
| Companion hike invites & photos | Link tagged hikes and companion photos (max 3, compressed) | Only between hike owner and tagged user |
| Hike photos & Summit Stamp Camera (`CAMERA`) | Visual record of hikes (max 3, compressed; camera stamps locally before optional upload) | Based on per-hike privacy setting (camera viewfinder never uploaded) |
| Packing checklists | Prepare for hikes, transferred to hike log | Never |
| Feedback submissions | Feature requests and bug reports | Never (only admin can view) |
| Fingerprint biometric | Processed on device only, never transmitted | Never |
| Bucket list (incl. priority & target month) | Save & prioritize mountains to climb later | Never (private to you) |
| FCM push tokens & notification records | Deliver push notifications per category; clear read anytime; 30-day auto-delete | Only visible to you (tokens deleted on sign out) |
| Conditions vote, tag votes & reactions | Best months heatmap, mountain tags, and hike emoji reactions | Aggregate public counts / follows hike privacy |
| Hike cost & hike type | Personal expense tracking + anonymous aggregate per mountain | Individual cost: only you; aggregate: public |
| Mountain coordinates (for weather) | Fetch 7-day forecast from Open-Meteo when you view a mountain detail | Only mountain's lat/lng sent — never your device location |
| Content flags & user reports | Community safety and spam moderation | Admin & appointed reviewers |
| Admin audit log & global announcements | Admin accountability and service broadcasts | Audit: admin only; broadcasts: all non-banned users |
| Device location & motion/barometer sensors (optional) | *Mountains Near Me*, *3D Topo Map*, *AR Peak Finder*, *Altimeter*, *Return-to-Camp Compass*, *Daylight Countdown*, *SOS* SMS coordinates, & Active Climb `<150m` Summit Arrival detection | Foreground/session-only on your device — never sent to Summit Up servers |
| Calendar access (optional) | 1-tap & batch export of Planned/Group Hikes to your device calendar | Local device calendar only — never read or uploaded |
| Local SQLite & AsyncStorage data | Offline Field Waypoints, Offline Hike Sync Queue, drafts, Checkpoint Split Timer, preferences, GPX/KML routes, emergency contacts, offline topo cache & 5 Android widgets | Stored locally on your device only (synced hikes follow your account privacy) |
| Rain Mode volume key & Quick Settings Tile | In-memory volume-key waypoint drop during Active Climb; 1-tap Altimeter launch | Local in-memory / deep link only — never logged or transmitted |
| On-device MP4 Journey Reel encoder | Encode Journey Replay MP4 video locally via Android MediaCodec/MediaMuxer | 100% on-device — shared/saved only when you choose |
| Error/crash reports (Sentry + R8 maps) | Diagnose bugs: anonymized de-obfuscated stack traces, breadcrumbs, user ID, app version | Sent to Sentry.io only; PII and sensitive fields are scrubbed |
