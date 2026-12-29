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
- Read-aloud uses a neural voice: Piper (`en_US-hfc_female-medium`) running in a Web Worker with onnxruntime-web. The worker source sits in the `voiceWorker` script block and starts from a Blob.
- Voice files load at run time from Hugging Face (model, 63 MB), jsDelivr (phonemizer, 18 MB), and cdnjs (onnxruntime, 11 MB). The model and phonemizer are kept in the Cache API (`starwords-voice-v1`), so the download happens once per device.
- Each sentence is synthesized to a WAV clip and played through one `<audio>` element. A silent loop starts in the tap handler so later clips may play. This path is not muted by the iPhone ringer switch.
- The voice is changed by editing `VOICE` in the worker. Voice ids are listed at huggingface.co/diffusionstudio/piper-voices.
- If the voice cannot load, the next tap uses the phone's built-in speech (`speechSynthesis`), which the ringer switch does mute.
- Kids-mode suggestions skip words already used in the current story.
- No sound effects.

## Regenerating icons

```
for s in 16 32 48 180 192 512; do rsvg-convert -w $s -h $s icon.svg -o icon-$s.png; done
```

The ICO is built from the 512 px render with Pillow (`sizes=[(16,16),(32,32),(48,48)]`).

## Naming

"Star Words" is a pun on a famous film title. Revisit if the suite's rule on trademark exposure matters for this one.
