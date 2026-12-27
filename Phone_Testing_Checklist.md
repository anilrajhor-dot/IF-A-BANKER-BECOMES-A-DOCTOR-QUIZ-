# Book Quiz v4 – Phone Testing Checklist (after GitHub Pages upload)

Status key: IMPLEMENTED = in the code. TESTED = verified only on a desktop emulator and a local test server. NOT YET TESTED on real phones: everything below.

## Before testing
1. Upload all 8 files to the live folder, replacing old ones.
2. Open the live URL once on Wi-Fi. Reload once. (The offline copy is saved during the first online visit.)
3. If old content shows, close the tab fully and reopen.

## Android (Chrome)
- [ ] Page loads, no sideways scroll, hero image shows
- [ ] "Install app" button appears; install; opens full screen from home screen
- [ ] Switch on aeroplane mode, open the installed app: does it load and run a quiz?
- [ ] English/हिं switch on home and during a quiz; progress kept
- [ ] Prescription, Challenge and Doctor's Diagnosis modes
- [ ] Daily 5, 50:50, timer, bookmark, A−/A/A+
- [ ] Speak/Listen in English and Hindi
- [ ] Revision screen; clear history asks for confirmation
- [ ] Certificate: PNG download, Print/Save PDF, WhatsApp image share, QR scan with another phone
- [ ] Scorecard: download, print, WhatsApp share
- [ ] Friend challenge link opens the same questions
- [ ] Feedback message: Share/Copy works
- [ ] WhatsApp link preview shows the hero image

## iPhone (Safari)
- [ ] Same checks as above
- [ ] Install: Share → Add to Home Screen (no install button on iPhone, hint shown)
- [ ] Offline: aeroplane mode, open the home-screen icon
- [ ] Print/Save PDF opens without a pop-up block
- [ ] Certificate/scorecard download goes through the share sheet

## Record
For each failed item note: phone model, OS version, browser, what happened. Send to the developer.
