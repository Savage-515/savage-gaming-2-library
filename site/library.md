# Rule 1: Framing for vertical shorts

Measured from the reference short Ahmed sent: place the gameplay in a centered band 1080 pixels wide and about 955 pixels tall, with black above and below.

For a 1600×720 recording, crop the source width to about 814 pixels, centered, then scale that crop to 1080×955 before placing it in the vertical frame.

Do not use a full-bleed 9:16 crop, and do not fit the whole 20:9 frame into the vertical frame with black bars. Crop the sides first, then place the band.

# Rule 2: Fixed identity panel and kill readout

Visual reference: https://youtube.com/shorts/bCbYd-3FfJU. Match the kill count, the game's kill phrase, and the killed hero portrait to the style shown in that reference, while keeping the gameplay band dimensions from Rule 1.

In the 1080×1920 vertical frame, keep the gameplay band exactly 1080×955, centered from y=482 to y=1437. The identity panel fills the top black area, about 482 pixels high. Keep all panel elements, including the kill phrase, in the black area and never over the gameplay; leave the lower black area below the band black.

The upper panel is part of the frame, not an overlay. It stays fixed and does not resize or reposition the gameplay band from Rule 1.

The panel carries five items:
1. The SAVAGE GAMING lockup at the left, with a red rule under it.
2. A red-outlined box at the right of the lockup, showing the kill's order in the reel.
3. Under the red rule, a headline reading KILL plus that same kill number, with KILL in white and the number in red.
4. At the right, a progress line showing the current kill number over the reel's total kills, such as 1/3, 2/3, 3/3.
5. Under the headline, the game's own kill phrase in English capital letters, changing to match the words shown or spoken for that kill, such as YOU HAVE SLAIN AN ENEMY, MEGA KILL, SHUT DOWN, or SAVAGE.

The game's own kill banner shows the killed hero's portrait on the right. Crop that portrait from the banner and place it beside the boxed count in the upper panel for that kill, matching the kill's order in the reel. Do not add or replace anything in the gameplay band or the game's banner.

# Rule 3: Hook and kill clip boundaries

Build the hook at the start of the reel from the kill clips themselves, cutting to the moment the game says the kill phrase. Counted footage follows these clip-boundary rules:

- Ordinary single-kill clips remain separate. Each begins 1.5 seconds before its own in-game banner and plays at normal speed through that banner's disappearance.
- When confirmed consecutive kills form one game multi-kill sequence, Double Kill, Triple Kill, Maniac, or Savage, record the approved sequence as one continuous clip. Start 1.5 seconds before the first kill in that sequence that is already in the approved kill set, not at an earlier unapproved kill. Apply that lead-in once, not once per internal kill. Preserve the selected kills in real time and in event order, without cuts, through the final approved kill banner's disappearance. Never add an unapproved kill to satisfy the sequence rule. If an uncut clip would require including an unapproved kill or omitting an approved one, stop and ask which events are approved.
- Inside that continuous clip, advance the kill number and current/total counter as each kill lands. Keep portraits already shown and add one portrait for each next victim in order, each with its own flash. Do not reset the panel, counter, or portrait row between kills in the sequence.

This sequence rule overrides separate per-kill clip boundaries and per-kill lead-ins only for approved kills within that sequence. Ordinary single kills keep their separate clip and their own 1.5-second lead-in.
# Rule 4: Cover and game-specific ending

Choose the cover from the most striking moment inside the gameplay. Add a hook word in a professional, creative treatment, use colors that suit the gameplay background, and place a PNG of the hero being played on the cover.

End the video with a question or line that fits the game. This replaces the on-screen follow CTA, rather than appearing alongside it. Keep the follow ask in the platform captions.

## Format 1: Kills

Activate this format when Ahmed sends a match and asks for `kills` or says `نعمل كيلات`. Use the user's supplied match and hero art. Build with Muse. This format is the approved reel-and-cover reference below, not the older v6.4 layout. It has a fixed visual system and per-video values. Do not hard-code the reference reel's six kills, hook, score, kill phrases, or end question.

Fixed across builds: canvas dimensions, panel and cover presentation, the hook structure, and clip-timing rules. The hook form stays an English kill count plus a two-word payoff; its wording and count are video-specific, not fixed copy. Per-video values include the approved audited kill set/count, score, game phrase, exact hook wording, victim portraits, and ending question.

Effective from the next Format 1 build onward, use the multi-kill sequence rule below. Do not retrofit the already approved current video; keep an approved export as-is unless Ahmed explicitly asks for a rebuild.

### Part A — Fixed visual constants

#### Canvas and sequence

- Reel canvas: 1080×1920. The reference export is 359/12 fps (29.9167 fps), 25.504 seconds, and 763 frames. These are measured reference metadata; duration is not fixed when the kill count changes.
- Counted-clip layout: black panel y=0–394 (395 px); full-width gameplay x=0–1079, y=395–1349 (1080×955 px); lower black band y=1350–1919 (570 px).
- Opening teaser: about 4.5 seconds, with gameplay x=0–1079, y=210–1164 (1080×955 px), and no KILL/counter panel. The first kill banner is already visible on frame 0. The reference teaser beats are about 0.30, 1.80, and 3.30 seconds. Preview up to three distinct selected kills; do not count teaser appearances.
- Counted clips use Rule 3 boundaries: ordinary single kills begin 1.5 seconds before their own banner; a qualifying multi-kill sequence begins 1.5 seconds before the first approved kill in that sequence and runs uncut through the final approved banner. Do not add a kill outside the approved set. Stop if no-cut structure and the approved selection cannot both be preserved. Teaser appearances do not count as full clips.
- Keep the source gameplay moving. Do not freeze or replace it with a still. In the reference, the end line is in the lower black band, not over gameplay; clear it fully at least 2.0 seconds before the final frame and keep gameplay moving afterward.

#### Counted panel geometry and style

Coordinates below are measured on the 1080×1920 approved reel. Text bounds are visible raster glyph bounds, not font-size measurements.

- Panel background: black / near-black; panel ends at y=394.
- SAVAGE GAMING / game-mark lockup is at the upper left. Its visible logo and wordmark stay as supplied; do not redraw them. The subtle dark-red header divider spans about x=120–891, y=140–143.
- Short coral accent rule: about x=121–206, y=174–180 (86×7 px).
- Current/total counter: upper right, visible glyph bounds about x=760–882, y=175–203; muted rose. Reference text is `01 / 06`, with spaces around the slash.
- Headline: `KILL` is white, about x=129–330, y=210–274; its sequence number is coral, about x=363–456, y=209–275. Do not color the word KILL coral.
- Kill type/phrase: uppercase pale yellow, about x=123–310, y=314–332 in the first reference kill.
- Long coral rule: about x=120–890, y=345–348 (771×4 px).
- The panel fields transition between kills; sampled frames show the white `KILL` and counter remaining while the sequence number and phrase briefly disappear. Keep the change animated, not as a frozen panel. Exact transition timing/easing is an open slot to measure on a build.

#### Victim portraits in the panel

- Add a circular portrait cropped from the victim side of that kill's own in-game banner. Which victim portraits appear is a per-video, per-kill value. Keep the circular crop and a coral-red ring as fixed elements, and keep each victim portrait smaller than the kill-number badge. Exact diameter remains open until the five-portrait row is measured.
- Place the portrait row immediately to the right of the `KILL NN` number, under the `NN / N` counter. The row grows left to right in banner order as each victim appears; do not replace portraits already shown in that clip. During a continuous multi-kill sequence, keep each portrait already shown and append the next victim portrait as each kill lands; each new portrait gets its own flash, and the row does not reset between kills.
- Size the row for up to five portraits side by side, the design limit. Derive badge size and gaps from the available panel space so all five fit without touching or overlapping the kill number, the counter, or either horizontal rule.
- Trigger a screen flash when each portrait appears.
- Open slots for the first rebuild: badge diameter; ring thickness; row x/y bounds; inter-portrait gap; and clearance to the kill number, counter, and rules. Also record the flash duration/frames and intensity. Fill these from the five-portrait check frame, not from the earlier single-portrait mockup.

#### Lower band and ending line

- Social row sits in the lower black band around y=1398–1435. Order: YouTube, TikTok, Instagram, Facebook, a thin coral divider, then plain text `@Savagegaming.515`.
- Approximate icon glyph bounds: YouTube x=284–318, y=1402–1428; TikTok x=348–378, y=1398–1432; Instagram x=408–442, y=1398–1432; Facebook x=470–504, y=1398–1432. Divider x=531–533, y=1403–1429. Handle x=560–793, y=1407–1435.
- The handle is plain text, not a rounded pill. The approved cover does not show this social row or handle.
- The ending question/line is video-specific. Keep it centered in the lower black band while gameplay continues above. In the reference, its visible glyph bounds were about x=187–893, y=1601–1670; it was last visible at frame 692 and fully gone at frame 693, 2.31 seconds before frame 762. Use the words and position as per-video content, not fixed copy.

#### Cover construction

- Separate 1080×1920 cover. Reference title glyph bounds: red count x=125–257, y=202–365; white `KILLS` x=319–953, y=202–365; payoff x=320–760, y=450–512.
- Coral underline: x=315–764, y=540–546 (450×7 px). Its clean sampled color is `#CE6259` (RGB 206,98,89). A full-width coral edge caps the gameplay strip at y=557–560; gameplay starts below it.
- Use the supplied hero art overlapping the gameplay strip and the Savage Gaming mark at bottom-left. Keep supplied brand art intact. Do not add a platform row or handle to the cover; neither appears in the approved cover.
- The raster shows a heavy uppercase sans style, but does not identify a font family. Do not substitute a font from the older library.

#### Type and color slots

- `FONT_FAMILY`: OPEN, cannot be identified from the raster reference.
- `FONT_SIZE_AND_WEIGHT`: OPEN, exact type settings cannot be recovered from raster glyph bounds; match the reference visually and record the actual build settings.
- `PANEL_CORAL`: sampled from the panel-rule core, approximately RGB(212,95,85) / `#D45F55`; the concept ring samples near RGB(214,86,86) / `#D65656`. Treat these as one coral visual token and confirm the exact rendered match in the first build. The cover underline separately measures `#CE6259`.
- `SCREEN_FLASH_DURATION`: OPEN until measured on the first implemented build.
- `COVER_HERO_ART_BOUNDS`: OPEN; preserve the approved overlapping treatment and measure final placement from the first cover build.

### Part B — Per-video values

Set these from the match, the current request, and the approved selection for that video. Do not reuse example values as defaults.

- `N`: the single audited count of qualifying kills in the approved kill set for this video. It is not fixed at six. The same `N` must govern the selected kill-event list, the panel counter denominator, the hook count, and the cover count. Do not adjust `N` to fit the edit. If any of these disagree, stop and reconcile the approved event list before publishing.
- For each selected kill: source timestamp, match-order number (`01` through `N`), game kill type/phrase as shown, scoreboard/event check, the player's own-hero portrait audit, and every victim portrait visible on the victim side of that kill's own banner.
- `NN / N` counter updates in match order. During a continuous multi-kill sequence it advances as each kill lands, without resetting between kills. Example only: `01 / 06` through `06 / 06`.
- Match score/result and any score display: read from this video's scoreboard. The approved reference does not establish a separate fixed score graphic or its placement; do not invent one.
- Hook/payoff copy: English, driven by this video's kill count and hero, using the count plus a two-word payoff as the pattern. The reference phrase `6 KILLS. NO EXIT.` is an example, not fixed copy. The teaser itself is the opening visual hook; frame 0 starts on the in-game kill banner.
- End question/line: choose for this video's gameplay; `WHO'S NEXT?` is an example, not fixed wording.
- Cover count and payoff copy change with the current video. Keep the reference's red count, white `KILLS`, payoff underneath, underline, gameplay strip, hero art, and brand mark.

### Audit, build, and delivery checks

Before editing, inspect the full match and audit each candidate: record its timestamp and type, check the team kill counter at the event, and verify Ahmed's own hero portrait is on the left of the in-game kill banner. A colored team ring alone is not proof. Exclude monsters, Turtle, Lord, and towers. Accept qualifying kill events such as Double Kill, Triple Kill, Maniac, Savage, Shutdown, Instant Kill, Solo Kill, and Mega Kill. Reconcile confirmed qualifying events with Ahmed's scoreboard row. Select only events that pass; order them by match time. If the candidate total, score reconciliation, or requested N is unresolved, stop and report it rather than padding or relabeling a kill.

Use game audio and sound effects only; no music, narration, or audio from another app's library. Return the rendered MP4, cover PNG, and a check sheet. Scan every consecutive frame pair for stillness; report method/threshold, longest run in frames and seconds, where it occurred, and any stillness in the final tail. Confirm gameplay moves through the last frame. On the check sheet record N, the counter, each selected kill's audit, the last ten frames, the frame where the end line first becomes fully gone, the last frame, and their time gap. Report actual measurements for each build.

Reference comparison only: the supplied six-kill sample is 25.504 seconds, 763 frames, 1080×1920, and 29.9167 fps. Its end line was fully gone by frame 693, 2.31 seconds before the final frame 762. The longest stillness run was two frames (about 0.07 seconds), around 12.10 and 15.74 seconds; the last ten frames were distinct. Do not treat those results as claims about a new video.

Do not add captions or hashtags to this format entry.
