# Emojillion - Product Requirements

Status: UI/UX agreed (2026-12-07). Architecture not yet discussed.

## 1. Summary

Emojillion lets the user pick any emoji, choose how many copies they want (1 to 1,000,000), and then either show them as an animated emoji rain on the phone screen or send them as text through WhatsApp, email, social apps and so on.

The first platforms are Android and web.

## 2. Why and for whom

- **For the user at a party:** turn the phone toward a friend, let emojis rain down, stop the rain to reveal "×1,000,000 🍕", and get a laugh.
- **For the user in a chat:** drop a wall of emojis into a conversation without pasting them by hand.
- **For the course:** Emojillion is a university learning project. Its main goal is practice writing Flutter widgets (Stateless and Stateful), not shipping fast. That is why the emoji picker is built by hand instead of taken from a ready-made picker widget.

### Honest assessment

As a pure party trick, a static screen full of emojis is thin. The fun comes from the animation and the punchline (the count reveal after the rain stops). Sending is the stronger everyday use.

## 3. Goals, non-goals, anti-goals

### Goals

- Browse, filter and search the full emoji list.
- Choose any count from 1 to 1,000,000.
- Show the emojis as a full-screen steady rain that ends with the count reveal.
- Send or copy the repeated emojis as plain text.
- Run on Android and web.

### Non-goals for v1

- Skin tone picker. Only default (yellow) emojis are shown. **Planned as a next feature.**
- Recently used emojis. Remembering them across launches needs a storage package. **Candidate for later.**
- Any text in the sent message besides the emojis.
- Accounts, settings screen, history, iOS and desktop builds.

### Anti-goals

- No state management packages. App state uses plain Stateless and Stateful widgets only.
- No ready-made emoji picker widget. The picker is written by hand.
- The show screen must not stutter, whatever the count.

## 4. Constraints

- Flutter, Android and web first.
- No external state packages. Platform packages such as sharing and keeping the screen awake are allowed.
- Emoji data comes from the [`emojis`](https://pub.dev/packages/emojis) package (see section 7).

## 5. User flow

```
Screen 1: Pick ──tap emoji──> Screen 2: Make ──Show──> Screen 3: Rain
                                   │                       │
                                   ├──Send──> share sheet  tap: stop, reveal count
                                   └──Copy──> clipboard    tap again: back to Screen 2
```

The back arrow on Screen 2 returns to Screen 1 with the search text and the selected filter still in place.

## 6. Screens

### 6.1 Screen 1 - Pick (home)

```
┌────────────────────────┐
│ Emojillion             │
│ [🔍 Search emojis    ] │
│ (All)(😀)(🐶)(🍕)(⚽)…│
│ 😀 😃 😄 😁 😆 😅 🤣 │
│ 😂 🙂 🙃 😉 😊 😇 🥰 │
│ 😍 🤩 😘 😗 😚 😙 🥲 │
│ …                      │
└────────────────────────┘
```

- **Search box** at the top. It matches part of the emoji name, case-insensitive, so "piz" finds 🍕.
- **Group filter chips** in one horizontally scrollable row: "All" plus one chip per emoji group (Smileys & Emotion, People & Body, Animals & Nature, Food & Drink, Activities, Travel & Places, Objects, Symbols, Flags). The "Component" group (bare skin tone swatches, hair pieces) is hidden.
- Search and filter combine: "heart" with the Smileys chip on shows only the heart faces.
- **Grid** of all matching emojis. The number of columns adapts to the screen width, so wide web screens show more emojis per row instead of larger ones.
- **Empty state:** "No emojis found" when nothing matches.
- Tapping an emoji opens Screen 2 directly. There is no separate "select" button.

### 6.2 Screen 2 - Make

```
┌────────────────────────┐
│ ←                      │
│           🍕           │
│         pizza          │
│ How many? [   100   ]  │
│ (10)(100)(1K)(1M)      │
│ [ 🌧 Show ]            │
│ [ Send ]  [ Copy ]     │
└────────────────────────┘
```

- The selected emoji, shown large, with its name.
- **Number field:** digits only, numeric keyboard on Android, valid range 1 to 1,000,000.
- **Quick-pick chips:** 10, 100, 1K, 1M. A chip fills the field.
- **Invalid input** (empty, 0, over 1,000,000) disables Show, Send and Copy and shows a short hint below the field.
- **Show** opens Screen 3.
- **Send:** on Android it opens the system share sheet, which lists WhatsApp, email, social apps and so on. On web it uses the browser's share feature where available, otherwise it copies.
- **Copy** puts the text on the clipboard and shows a brief "Copied!" message.

### 6.3 Screen 3 - Rain (show)

```
┌──────────────────────┐
│  🍕     🍕   🍕       │
│     🍕       🍕  🍕   │
│ 🍕   🍕  🍕     🍕    │
│    🍕     🍕    🍕    │
│                      │
│     tap to stop      │
└──────────────────────┘
```

- Full screen, always dark, with no app bar and no buttons.
- **Steady rain:** emojis fall from the top in a continuous loop, each with its own size, speed and spin. Chosen over a "pile-up" and a "confetti burst" variant, which were prototyped and compared.
- **Tap to stop:** new emojis stop appearing, the ones already falling leave the screen, and the count appears large in the middle, for example "×1,000,000 🍕".
- **Tap again** to return to Screen 2.
- **At most about 200 emojis are on screen at once**, whatever the count. The counter shows the real number. This keeps the animation smooth for a million.
- The screen stays awake while Screen 3 is open.

## 7. Emoji data

The [`emojis`](https://pub.dev/packages/emojis) package (version 3.3.0 checked on 2026-12-07) provides:

- A list of all emojis, each with a name, a character, a group and a subgroup.
- Lookup by group, used for the filter chips.
- Keyword search, but only by exact whole keyword. The app therefore does its own substring search over names.
- Skin tone variants generated from base emojis, not listed separately. v1 uses base emojis only.

The package claims Unicode 18 support. The newest emojis show as empty boxes on devices and browsers that don't support them yet. That is expected, not an app bug.

## 8. Sending and its limits

- Send and Copy always pass the **full** text, including for 1,000,000. The app does not cap the count.
- **Known risk:** Android passes shared text between apps through a channel limited to about 1 MB. A million 🍕 is about 4 MB, so sharing very large counts will most likely fail inside Android before WhatsApp ever sees it, possibly as a crash. The clipboard has the same limit. Behavior on web depends on the browser.
- **Required behavior:** when sharing or copying fails, show a friendly message such as "That's too many for sharing. Try a smaller number." instead of crashing.
- **Early test:** share and copy 1,000,000 emojis on a real Android device. If the failure turns out to be a crash the app cannot catch, revisit this decision. The option considered was to share plain text up to a safe size and a `.txt` file above it, since files are not subject to the 1 MB limit.

## 9. Look and feel

- Material 3 with one bright accent color, following the system light or dark mode.
- The emojis provide the color, so the rest of the UI stays plain.
- The rain screen is always dark so the emojis stand out.

## 10. Decision log

| Decision | Choice | Reason |
|---|---|---|
| Show style | Steady rain, tap to stop and reveal the count | User's pick after comparing three live prototypes |
| Maximum count | 1,000,000 | The app's name and the "million" joke |
| Send cap | None, send the full count | User's choice. The risk is documented in section 8 |
| Message text | Emojis only | Keeps it a pure wall of emojis |
| Picker | Built by hand on the `emojis` package | The course goal is practicing widgets |
| Home screen | Full emoji grid with search and filters | User's choice. Count and actions move to Screen 2 |
| Skin tones | Default yellow only | Keeps v1 small. Planned for the next version |
| Recently used | Dropped | Needs a storage package. Candidate for later |

## 11. Next steps

1. Discuss the architecture: the widget breakdown, which widgets are Stateful, and how screens pass the emoji and the count between them. No state packages.
2. Choose the platform packages for sharing and for keeping the screen awake.
3. Write the implementation plan.
4. Build, starting with an early real-device test of sending 1,000,000 emojis.
