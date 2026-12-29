# Star Words

Fill-in-the-blank story game for kids. Part of the retro-space suite.

## Layout

- `index.html` holds everything: styles, markup, the 100 stories, and the script. No build step.
- `icon.svg` is the icon source. `favicon.ico` (16/32/48), `favicon-32.png`, `icon-192.png`, and `apple-touch-icon.png` (180) are rendered from it.

## Stories

- Stories live in the `<script type="text/plain" id="data">` block, one per line: `Topic|Title|Text`.
- Blanks are written `[type]`. Types: `adj noun plural verb ving ved adv num color animal food place name body exclaim sound`.
- `[type#n]` reuses one answer wherever the same type and number appear in a story, for example `[name#1]` for a recurring character.
- Each story has 10 to 12 prompts. A reused blank counts once.
- Labels, kids-mode hints, and suggestion words for each type are in the `TYPES` table at the top of the script.

## Behavior

- Two modes. Kids shows the grammar term, a plain hint, four suggested words, and a random-word button. Classic shows the grammar term only.
- Stories are dealt from a shuffled deck saved in localStorage (`starwords.deck`), so none repeats until all have come up.
- Filled words are capitalized at the start of a sentence, and "a" becomes "an" before a vowel.
- Read-aloud uses the Web Speech API (`speechSynthesis`), one sentence per utterance, all queued inside the tap handler, with the current sentence highlighted. For the iPhone ringer switch, the audio session is set to "playback" and a silent looping clip plays while reading. A status line under the button reports when no speech starts within three seconds.
- No sound effects.

## Regenerating icons

```
for s in 16 32 48 180 192 512; do rsvg-convert -w $s -h $s icon.svg -o icon-$s.png; done
```

The ICO is built from the 512 px render with Pillow (`sizes=[(16,16),(32,32),(48,48)]`).

## Naming

"Star Words" is a pun on a famous film title. Revisit if the suite's rule on trademark exposure matters for this one.
