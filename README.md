# Foxaboo

A home photo hunt for kids aged 4–8. The app picks something to find (an item
or a colour), the child runs around the house with the phone and takes a
photo, and a narrator says the word in two languages.

Everything runs on the phone: recognition is on-device, photos are deleted
right after the check, and the app has no account, analytics or ads.

## Status: playable app

The app follows the design: start screen, task card, camera hunt with an
"almost" sheet, reward, time up, round summary, sticker album, parent gate
and parent zone. A round is 5 targets from colours or one room; the timer
(30/45/60 s per item, set by the parent) stops while the child reads a hint,
while a photo is checked and while the app is in the background.

Rules the code keeps:

- **Nothing leaves the phone.** Recognition is on-device, each photo is
  deleted right after the check, there is no account, analytics or ads. The
  manifest strips INTERNET, network state, audio, storage and push
  permissions that libraries (ML Kit's usage logging, Firebase) add, and CI
  fails if the built APK asks for anything but the camera
  (`tool/check_permissions.sh`). The first screen tells parents so. Fonts are
  bundled (Baloo 2 and Nunito, OFL), never downloaded.
- **Any language pair.** UI and content in Polish, English, German, Spanish
  and French; the parent picks the child's language and the one to learn.
  The narrator uses the phone's own text-to-speech for now
  (`lib/narrator/narrator.dart`), to be replaced by recordings.
- **Parent gate** (three digits written as words) in front of the parent
  zone, the purchase and the "Grown-up: this is X" override.
- **Free play:** colours and the kitchen. The rest is one Google Play
  purchase (`full_unlock`), only in the parent zone. Debug builds have a
  "test unlock" button instead.
- **Two recognisers for items.** ML Kit's image labeler plus an object
  detector (EfficientDet-Lite2 on COCO, MediaPipe, Apache 2.0, in
  `assets/models`); the better verdict wins. ML Kit describes the whole
  scene and has no label for laptop, keyboard, remote, book, bed or fridge,
  so big objects like a sofa often lost to "Room" or "Wall". On 600 Open
  Images photos the detector finds sofa 80%, TV 93%, laptop 67% at about 1%
  false positives (`detectorThresholds`).
- **Items are concrete things** (laptop, toy car, teddy bear), each with an
  illustration of exactly that thing in `assets/illustrations`, drawn by
  `tool/illustrations/make_illustrations.py`. The album shows these
  pictures, never photos.
- The word in the language being learned is the big one on every screen.
- Up to three children, each with their own album and stats.

The recognition test from the spike is still there: parent zone →
"Recognition test". The goal stays **at least 80%** found within two photos.

## Run it

```sh
flutter pub get
flutter test
flutter run            # on an Android phone with USB debugging
flutter test tool/screenshots --update-goldens   # PNGs of every screen
```

CI builds a release-mode test APK in GitHub Actions
(`--dart-define=FOXABOO_TEST_BUILD=true` adds a "test unlock" button). A phone signed
in to GitHub can download it directly:

- stable, built from `main` (the `main-latest` release):
  https://github.com/MichalStaszel/Foxaboo/releases/latest/download/foxaboo.apk
- the newest pull request push (the `spike-latest` prerelease), for trying a change
  before it is merged:
  https://github.com/MichalStaszel/Foxaboo/releases/download/spike-latest/foxaboo-spike-debug.apk

## Layout

```
lib/
  app/          app, routing, theme (colours and fonts from the design)
  content/      content pack models and loading
  data/         profiles, settings, finds and rounds (shared_preferences)
  game/         round rules: picking targets, hunt clock, parent gate
  l10n/         languages and UI strings (pl, en, de, es, fr)
  narrator/     Narrator interface; text-to-speech for now
  purchase/     the one-time unlock (Google Play Billing)
  recognition/  Recognizer: ML Kit labels + object detector for items,
                HSV for colours
  widgets/      fox mascot, stickers, buttons, timer ring
  features/     home, round, album, parent (gate + zone), setup, spike
assets/content/base/pack.json   items, colours, words in 5 languages,
                                ML Kit labels and detector classes
assets/illustrations/           one SVG per item
assets/models/                  EfficientDet-Lite2 (int8, 7.5 MB)
assets/fonts/                   Baloo 2 and Nunito with their OFL licences
tool/screenshots/               renders every screen to PNG for review
```

To add an item, add it to `pack.json` with its words in every app language,
an illustration, the detector classes (COCO) and/or the ML Kit labels
that count as finding it. The labels must come from the
[ML Kit base model label list](https://developers.google.com/ml-kit/vision/image-labeling/label-map);
`test/content/base_pack_test.dart` checks this.

Thresholds for hit / almost / miss live in `LabelThresholds` and
`ColorThresholds` and are meant to be tuned with spike results.
