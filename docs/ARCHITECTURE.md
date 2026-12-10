# Emojillion - Architecture

Status: not yet discussed. This document holds the technical constraints and findings gathered so far. What the app does is in [PRODUCT.md](PRODUCT.md).

## 1. Constraints

Emojillion is a university learning project whose goal is practice writing Flutter widgets (Stateless and Stateful). These constraints follow from that goal and apply to all code:

- Flutter, targeting Android and web first.
- No state management packages. App state uses plain Stateless and Stateful widgets only.
- No ready-made emoji picker widget. The picker is written by hand.
- Platform packages, such as for sharing and keeping the screen awake, are allowed.

## 2. Emoji data

Emoji data comes from the [`emojis`](https://pub.dev/packages/emojis) package (version 3.3.0 checked on 2026-12-07). It provides:

- A list of all emojis, each with a name, a character, a group and a subgroup.
- Lookup by group, used for the filter chips.
- Keyword search, but only by exact whole keyword. The app therefore does its own substring search over names.
- Skin tone variants generated from base emojis, not listed separately. v1 uses base emojis only.

The package claims Unicode 18 support.

## 3. Rain rendering

- At most about 200 emojis are on screen at once, whatever the count. The reveal shows the real number. This keeps the animation smooth for a million.

## 4. Sending

- **Known risk:** Android passes shared text between apps through a channel limited to about 1 MB. A million 🍕 is about 4 MB, so sharing very large counts will most likely fail inside Android before WhatsApp ever sees it, possibly as a crash. The clipboard has the same limit. Behavior on web depends on the browser.
- **Early test:** share and copy 1,000,000 emojis on a real Android device. If the failure turns out to be a crash the app cannot catch, revisit the "no send cap" decision. The option considered was to share plain text up to a safe size and a `.txt` file above it, since files are not subject to the 1 MB limit.

## 5. Look and feel

- Material 3.

## 6. Later features

- Recently used emojis need a storage package to be remembered across launches.

## 7. Decision log

| Decision | Choice | Reason |
|---|---|---|
| Picker | Built by hand on the `emojis` package | The course goal is practicing widgets |
| Search | Own substring search over names | The package only matches whole keywords |
| Rain | Cap of about 200 emojis on screen | Smooth animation for any count |

## 8. Open questions

1. The widget breakdown, which widgets are Stateful, and how screens pass the emoji and the count between them.
2. The platform packages for sharing and for keeping the screen awake.

Once these are settled, the implementation plan goes in IMPLEMENTATION.md.
