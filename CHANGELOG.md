# Changelog

## 2.3.2

Fixed
- **Holding play/pause really starts a story from the beginning.** Music Assistant remembers how far into an
  audiobook or podcast episode it got and continued from there, so a held button started the book again but in the
  middle (for a single audiobook with chapters, never from chapter 1). The box now takes the speaker back to 0 once
  the new queue plays. It waits for the new queue first, so the jump is not lost on the old one. Music is unchanged.

## 2.3.1

Fixed
- **The "success" beep only plays when the card can really start.** If the speaker is missing or unavailable, the
  box now plays the "unknown" sound instead of beeping happily and then staying silent. If Music Assistant refuses to
  play a card, the box also plays the "unknown" sound, and the error is logged.
- The beep and the start of playback now run side by side, so scanning a card feels quicker.
- Work started by scans, buttons and lifting a card now belongs to the integration: it finishes or stops cleanly when
  the integration is reloaded, and a failure is logged with details instead of being lost.
- With **phone scanning** on and more than one box, a card put on another box's reader no longer starts this box too.
- With more than one box, the actions (`play_card`, `stop`, `restart`, `sleep_timer`, `set_speaker`,
  `weekly_summary`) now need `entry_id` and say which boxes there are, instead of quietly using the first box.
  With one box nothing changes.

## 2.3.0

Added
- **Visual editor for both dashboard cards**: when you add or edit *NFC Story Box* or *NFC Story Box – statistics*
  in the dashboard editor you now get a form (label text, default style, paper, title, days shown …) instead of
  having to write YAML. English, Icelandic and Swedish.

## 2.2.0

Added
- **Play from the start**: holding the play/pause button down starts the current story again from the beginning
  (the reader sends a new `restart` button event, so the reader needs the updated `esphome/nfc-story-box-reader.yaml`;
  short press is unchanged but now fires on release). Also available as the action `nfc_story_box.restart`.

## 2.1.0

Added
- A card can have **several NFC cards or chips** (tab *Cards* → "More cards or chips that start this"). Any of
  them starts the same card and counts as the same card for resuming, history and statistics. A newly
  scanned chip can also be added to an existing card straight from the scan banner.
- **No label** option for cards whose chip is glued to a book or object: they are never selected for printing
  and are skipped by "Select all" and "Only unprinted".

## 2.0.0

Changed (breaking)
- The integration is now called **NFC Story Box** (domain `nfc_story_box`), so it can be shared. Everything
  that carried the old name changed with it: actions (`nfc_story_box.play_card` …), events
  (`nfc_story_box_card_scanned`, `nfc_story_box_weekly_summary`), the cards (`custom:nfc-story-box-card`,
  `custom:nfc-story-box-stats-card`) and the websocket commands.
- Setting up a box now asks for a name; the weekly summary and cards use that name instead of a fixed one.
- Card label defaults are neutral (brand "NFC Story Box", return text "…return me to my owner"); set
  `brand` and `return_text` in the card's YAML to personalise them.

Added
- *Move it over* when adding the integration: takes the cards, labels, history and settings from the
  pre-release version (`vordisarvarpid`) and switches it off.

Removed
- The one-time import from the old blueprint automation.

## 1.3.1

Added
- New option "Also play cards scanned with a phone" (off by default). When on, a card held to a phone with
  the Home Assistant app plays just like on the box. When off, only the box's reader counts.

## 1.3.0

Added
- Swedish: the integration (settings, entities, services, messages) and both cards are now available in
  Icelandic, English and Swedish. The language follows your Home Assistant profile language.
- The weekly summary message is written in the Home Assistant language (Icelandic, Swedish, otherwise English).

## 1.2.6

Improved
- The weekly summary's "send to" setting is now a list of the notification actions that exist in Home
  Assistant (phones, tablets, groups) where you can pick several, instead of a text field. Typing another
  action is still possible. A text value from an older version keeps working.

## 1.2.5

Improved
- The settings page is now in four folding groups (Speaker and reader, Playing, Quiet hours and limits,
  Statistics), and every setting has a short explanation.
- Settings are checked before saving: a half-set quiet period, a malformed action name, or a weekly-summary
  notification action that does not exist are refused with a clear message, and what was typed is kept.
- The first-setup form now has a label for "Play only on this speaker" too.

## 1.2.4

Fixed
- "Play only on the chosen speaker": the box now waits until Music Assistant has moved the speaker off the
  group's queue after the group is switched off. Before, the play command could switch the group on again.

## 1.2.3

Added
- New setting "Play only on the chosen speaker". When the speaker is a member of a Music Assistant group
  that is switched on, Music Assistant plays on the whole group. With this setting on, the box switches
  that group off first and plays on the chosen speaker alone. Off by default.

## 1.2.2

Fixed
- A Spotify audiobook (or other item Music Assistant can't look up by address) no longer shows
  "Not found in Music Assistant" when it can be found by its title.

## 1.2.1

Fixed
- On phones the card dialog's buttons (Save changes, Done) no longer end up under the navigation bar.
  The page uses the phone's reported bottom inset; if an app doesn't report it, set `safe_bottom: 48`
  (pixels) in the card's config.

## 1.2.0

New
- **Statistics card** `custom:nfc-story-box-stats-card`: today / this week / daily average / plays,
  a bar chart per day (music and stories), most played cards, cards not played for 30+ days,
  a weekday × hour heat map, stories in progress, time per speaker and the latest plays.
- Listening is logged per day (card, hour, speaker, music or story) and kept for 90 days.
- Sensors "Listened this week" and "Most played card"; switch "Record statistics".
- Weekly summary on Sundays at 18:00: event `nfc_story_box_weekly_summary`, plus a notification if an
  action is set in the settings; also available as the action `nfc_story_box.weekly_summary`.
- Websocket commands `nfc_story_box/stats` and `nfc_story_box/reset_stats` (admin).

## 1.1.0

New
- Stories remember their place per card; a series can play the next book each time.
- Per card: own speaker, own start volume.
- Control cards: stop, sleep timer, change speaker, surprise.
- Quiet hours (lower maximum volume, optionally stories only), daily listening limit, sleep timer.
- "Listened today" sensor, play counts and history per card.
- Card page: link all NFC cards one after another; status line; control cards group.
- Diagnostics download and repair notices (speaker unavailable, Music Assistant missing).
- Actions `nfc_story_box.sleep_timer` and `nfc_story_box.set_speaker`.

Changed
- The same card put back while it is still playing no longer restarts it.
- Lifting a card only pauses what the box itself started.
- The maximum volume is held while the box plays, not only for the box's buttons.
- The "bye" sound is only played when the music really pauses (needs the firmware in `esphome/`).
- The PDF library and fonts ship with the integration; nothing is fetched from the internet.
- The card page is only downloaded on dashboards that show it.
- Changing labels and print settings, and playing unsaved cards, needs an administrator.
- The card dialog no longer jumps when a message appears.
- When the speaker is part of a Music Assistant group that is switched on, the box follows the group
  (pausing, limits and remembered places work there too).

## 1.0.0

First version as an integration (moved from the "Tónaval – NFC spilari" blueprint).
