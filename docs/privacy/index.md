---
title: Ira Assistant privacy policy
---
{% raw %}
# Ira Assistant: privacy policy

Effective 6 December 2026 (first written 2026-11-19; the camera section added 2026-12-04). Published at
https://rahulghosh111111.github.io/Personal-Assistant-releases/privacy/

## In short

Ira is a voice assistant that runs on your own PC. It needs no account, shows no ads, has **no telemetry**, and
never sells or shares anything about you. What you say is understood on your PC; it is not recorded or uploaded. The camera is used only if you turn on camera
gestures, and its pictures never leave your PC.
Ira goes online only for the things listed below, and sends only what each one needs.

## The microphone

- While Ira is unlocked it listens all the time, to hear its commands. Speech is turned into text **on this PC**
  (a local speech model). The sound is not recorded, kept or uploaded.
- The window and the tray icon always show when the microphone is live; privacy mode (one click, or
  Ctrl+Shift+P) turns it off.
- When you tell Ira it misheard you ("that's wrong", "galat suna"), that one short clip and your correction are
  saved in your data folder (`dataset`) so it learns your words. They stay on this PC; delete the folder to
  remove them.
- The version installed from a zip file (not the Microsoft Store version) can send your speech to Google's speech
  service, but only if you switch to its older speech engine or turn on its online boost. The Microsoft Store
  version never does.

## The camera (camera gestures)

- Camera gestures are **off** until you turn them on (Preferences > Camera gestures). Ira never opens the camera
  for anything else.
- While they're on, the camera is used only when Ira is unlocked and listening. It closes when Ira is locked, in
  privacy mode, or when you turn gestures off. The window shows "Camera on" whenever it is open, and Windows' own
  camera light and privacy settings apply as for any app.
- Each picture is looked at **on this PC**, in memory, to find your hand and move the pointer, and then dropped.
  With the head pointer (hands-free), it finds where your eyes, nose and mouth corners are, only to tell which way
  your head points, and is dropped the same way. With face clicks on, it also finds the outline of your eyes,
  eyebrows and lips, only to tell whether you wink, open your mouth or raise your eyebrows; only four numbers
  from each picture (how open each eye is, how open the mouth is, how high the eyebrows are) are used, for a few
  seconds, in memory, and never kept.
  Pictures are never saved, recorded, logged or uploaded. Ira doesn't recognise faces or tell who anyone is from
  the camera.
- What is kept, on this PC only: your gesture setup (which camera and hand, the area your hand covers, how close
  a pinch is, how the pointer feels, hand or head: numbers only), your own gestures (numbers describing the hand's shape or
  path, never pictures; encrypted) and what each of them does (encrypted). Settings > Privacy shows what is kept and
  deletes all of it ("Delete my gesture data"); it also goes with the rest of Ira's data, and a gesture is removed
  when you delete it in My gestures. "Export my data" includes your setup, how the pointer feels and each gesture's
  name and what it does, but not the numbers describing your hand.
- If Windows' camera privacy setting is off for Ira, Ira says so and Settings > Privacy opens that setting.
- A gesture runs only the command you gave it, through the same safety checks as your voice: anything risky asks
  you first.

## Your voiceprint (biometric data)

Ira can recognise your voice, so that only you can unlock it and give it commands. Before anything is recorded
for it, Ira shows what is kept and asks you to agree:

- Your voiceprint is a set of numbers made from a few recordings, not the recordings themselves. It is
  encrypted, kept only on this PC, and used only to know it's you.
- It is updated a little from your own commands so it keeps knowing you. The check against played-back
  recordings keeps encrypted fingerprints of what it accepted, never the sound.
- You can delete it any time in **Settings > Security > Delete my voiceprint**; Ira then works with your
  passphrase. Ira works without a voiceprint at all.
- A household member's voiceprint is recorded only after they agree, and is deleted when you remove them.

## What stays on your PC

All of this stays on your PC, encrypted where marked:

- your settings and your own commands;
- the activity history (encrypted; Settings > Privacy can clear it);
- things you ask Ira to remember ("remember …"; encrypted; "forget everything" removes them);
- your contacts, reminders and scheduled jobs (reminder text encrypted);
- the index of your files, only if you turn file search on (encrypted; Settings > Files can forget it);
- the assistant's own browser profile: the sign-ins of sites you use in that browser;
- the debug log, which at its normal level holds what Ira did, not what you said;
- problem reports, with paths, names, email addresses and other personal text removed;
- AI answers you choose to report ("Report this answer…"): a file you may send yourself.

The encryption key is protected by Windows for your account.

## What goes online, and what is sent

| Service | When | What it receives |
|---|---|---|
| Wikipedia (wikipedia.org, en.wikipedia.org and other languages) | "explain …" and "Read more" | the topic you asked about |
| DuckDuckGo's answer service (api.duckduckgo.com) | "explain …", when Wikipedia has nothing | the topic |
| Wikidata (wikidata.org, query.wikidata.org) | "who is the prime minister of …", capitals | the place or office named |
| MET Norway (api.met.no) | the weather | the place's coordinates, rounded |
| OpenStreetMap Nominatim (nominatim.openstreetmap.org) | the first time you ask about a place's weather | the place's name |
| Frankfurter (api.frankfurter.dev, European Central Bank rates) | exchange rates | the two currency codes |
| Your own news feeds and calendar link | if you add them | a normal request for that address |
| Hugging Face (huggingface.co) and GitHub (github.com and its download servers) | downloading the voice, language, hand-tracking and face models, once (the Microsoft Store version has the camera models inside it) | a request for the file |
| Updates: the Microsoft Store; the zip version uses GitHub (api.github.com, github.com) | checking for and getting updates | a request for the release list and files |
| Your email server (IMAP) | only if you set up email alerts | your sign-in, to read new mail's sender and subject |
| Gmail (smtp.gmail.com) and ntfy.sh | only if you turn on phone control (zip version only) | the email to you; a one-time code for each button you press |

Every request says it comes from "IraAssistant/<version>" and, once set, the app's public contact. Nothing about
you is added. Everything is sent over HTTPS.

**Only on this PC:** `127.0.0.1` is your own PC. Ira uses it to talk to Ollama if you installed it, and to
control its own browser. Nothing leaves the PC there.

## Pages Ira opens in your browser when you ask

When you ask Ira to open, search or play something, it opens the page in your browser, as you would. These
include Google (google.com, maps.google.com, mail.google.com), YouTube (youtube.com), Bing (bing.com),
DuckDuckGo (duckduckgo.com), WhatsApp Web (web.whatsapp.com), Instagram (instagram.com, ig.me), Facebook
(facebook.com), X (x.com), LinkedIn (linkedin.com), Amazon (amazon.in), Flipkart (flipkart.com), Apple
(apple.com) and Wikipedia. When you name one of these by voice, Ira opens it too: Google Drive, Docs, Sheets,
Meet, Calendar, Photos, Translate and News (drive.google.com, docs.google.com, meet.google.com,
calendar.google.com, photos.google.com, translate.google.com, news.google.com); shopping and food (paytm.com,
myntra.com, meesho.com, ajio.com, nykaa.com, bigbasket.com, blinkit.com, zeptonow.com, jiomart.com, swiggy.com,
zomato.com); video and music (hotstar.com, primevideo.com, netflix.com, sonyliv.com, zee5.com, jiosaavn.com,
gaana.com, wynk.in); travel (irctc.co.in, makemytrip.com, goibibo.com, redbus.in, m.uber.com,
book.olacabs.com, in.bookmyshow.com); money and jobs (kite.zerodha.com, groww.in, onlinesbi.sbi, naukri.com,
in.indeed.com); government services (digilocker.gov.in, uidai.gov.in, incometax.gov.in, epfindia.gov.in,
web.umang.gov.in); and news and cricket (timesofindia.indiatimes.com, ndtv.com, anandabazar.com, bhaskar.com,
cricbuzz.com, espncricinfo.com). Naming one only opens its page, and Ira never types passwords, one-time codes or
card numbers on any site (a rule enforced in its code). Those sites' own privacy policies apply to your visit. Messages and posts go through
your own apps and accounts, and Ira sends one only after reading it back to you and getting your yes. In the
Microsoft Store version Ira never sends a message or post itself: it opens your WhatsApp chat with the message
filled in, and you press Send.

## The AI

Conversation mode, file summaries and some explanations are written by an AI model that runs on this PC. Its
answers are marked "AI-generated" in the window and can be wrong. A local safety check stops answers that are
harmful; if you speak of hurting yourself, Ira gives you help resources instead. "Report this answer…" saves an
answer and your question in a file on your PC for you to send if you want; nothing is sent by itself.

## Children

Ira isn't aimed at children under 13, and doesn't knowingly collect anything from them.

## Removing your data

- The Microsoft Store version keeps its data in a folder Windows deletes when you uninstall the app.
- The zip version's uninstaller asks whether to keep your data.
- Before then, you can delete your voiceprint, clear the activity history, forget the file index and forget
  what Ira remembers, from Settings or by voice.

## Changes

If this policy changes, the new version is published at the same address with its date.

## Contact

Questions about privacy, or a request about your data: iraasistant@gmail.com

{% endraw %}
