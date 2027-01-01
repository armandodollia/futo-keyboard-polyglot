# FUTO Keyboard Polyglot

An automatically built, **modified** version of [FUTO Keyboard](https://keyboard.futo.org)
([source](https://github.com/futo-org/android-keyboard)) that makes FUTO's offline smart features work for languages
beyond English, plus the tooling to train models for your own language. It is not an official FUTO release.
FUTO Keyboard is licensed under the FUTO Source First License 1.1 (`LICENSE-FUTO.md`), which allows modification and
free, non-commercial sharing.

- **Transformer autocorrect and prediction in any alphabet:** Greek, Albanian (ë, ç), Cyrillic and others (patch 0001).
- **Dictation cleanup:** after voice input, an LLM tidies the transcript or turns rambling into a short message, on a
  server you run, on the phone itself, or both in parallel (patches 0002 and 0003).
- **Space bar touch area:** taps just above the space bar type a space instead of b/v/n/m (patches 0007, 0009 and 0012).
- **Missed spaces get put back:** autocorrect turns "thebcat" into "the cat" (patch 0012).
- **Typos it learned still get fixed:** leaving a typo of a common word in twice no longer turns autocorrect off for it
  (patch 0011).
- **Training tooling** (`training/`): the typing model, voice model, dictionary and cleanup model for a new language.

Languages built with it so far: Greek and Albanian (typing model, voice model, dictionary) and a Greek/Albanian/English
cleanup model.

## What's changed

### 0001: Unicode keystrokes

`patches/0001-unicode-keystrokes.patch` changes one file, `native/jni/org_futo_inputmethod_latin_xlm_LanguageModel.cpp`.

Stock FUTO passes only `a–z` keystrokes to the transformer language model, so a model for another alphabet can't
complete or correct what you type. With the patch:

- **Any letter works.** Typed letters are read as Unicode characters, not bytes.
- **Keys map to the model's letters.** For a model without FUTO's `<CHAR_A>`…`<CHAR_Z>` tokens, each letter key maps to
  the model's own single-letter token.
- **Capitalisation is Unicode-aware.**
- **No crash on unknown letters.** A letter the model has no token for no longer crashes the keyboard.
- **FUTO's own (English) models behave exactly as before.**

It is based on [stamchry/android-keyboard@5795368](https://github.com/stamchry/android-keyboard/commit/5795368), cut down
to what the feature needs. To use a non-English typing model, also turn on Settings → Developer → "Allow transformer
models on non QWERTY layouts".

### 0002: Dictation cleanup

`patches/0002-dictation-cleanup.patch`. After voice input, the transcript can be cleaned (light: punctuation, fillers,
self-corrections) or rewritten (rambler: a short, clear message) by an LLM. It is set up under Settings → Voice input
→ Dictation cleanup:

- **Remote server:** any OpenAI-compatible server, e.g. llama-server on your own PC over Tailscale. The API key is
  optional, so it can be left blank on a trusted tailnet.
- **Parallel with the on-device model**, with a configurable strategy: prefer remote, fastest wins, remote only, or
  local only.
- **Swearing is not softened.** The model is told to keep it, and a result that lost a swear word is rejected: the next
  option or the raw transcript is used instead. That check uses a word list for English, Greek, Albanian and Spanish, so
  other languages and new slang rely on the model alone.
- **Private fields:** password fields are never cleaned, and in fields an app marks as private (incognito tabs) nothing is
  sent to the server. Only the on-device model is used there, and without one the text stays as dictated.
- **Keep original:** tap during "Cleaning up…" to keep the raw transcript.
- **Any language:** the prompt names the language Whisper detected, in English, which is also the name the cleanup models
  are trained with. On a keyboard with several languages, each dictation is cleaned in the language you spoke.
- **Falls back to your words:** an incomplete, failed or timed-out cleanup is never used. The raw transcript is, with a
  short notice.

The feature is off by default. The build declares the INTERNET permission, which it uses only to contact the server
you configure and, for model downloads (0004), GitHub and Hugging Face.

### 0003: On-device cleanup

`patches/0003-on-device-cleanup.patch`:

- **Separate native library:** `libllmcleanup.so` is built from a pinned modern llama.cpp (`patches/llama.cpp.version`,
  fetched at build time) for 64-bit devices, with hidden symbols so it never clashes with FUTO's own copy. It needs a
  processor with the dot-product and half-precision instructions (most phones since about 2019, or AVX2 on x86). Others are
  told that it isn't available.
- **Memory:** the model loads on first use and is freed after two minutes without a cleanup, or when Android runs low on
  memory.
- **Import a model:** under Dictation cleanup, *Import on-device model (.gguf)* loads a fine-tuned cleanup model, e.g. a
  Qwen3-1.7B at Q4_0 (~1 GB).
- **Fully offline** when used alone, or as the backup for the remote server.

### 0004: Model downloads

`patches/0004-model-downloads.patch`. The app downloads ready-made models instead of you fetching files in a browser
and importing them:

- **Per language:** each card under Settings → Languages & Models shows "Available for <language>" with the typing
  model, voice model (choice of size) and dictionary, and "Update available" when a newer version is published.
- **Dictation cleanup:** *Download on-device model (1.0 GB)*, or one shared base plus a small file per language (0005).
- **Safe:** nothing downloads without a tap, a metered connection asks first, the SHA-256 is checked, and the file is
  installed exactly like a manual import. The old model is only replaced once the new one is complete. The list comes from
  [`models/index.json`](models/index.json).

### 0005 and 0006: Per-language cleanup models

`patches/0005-cleanup-adapters.patch` and `patches/0006-dialect-adapters.patch`. Instead of one model for several
languages, a shared base (1.0 GB, downloaded once) works with a small file (about 35 MB) per language:

- **Used first:** a language with its own file uses base + file, any other language uses the single model if installed.
- **Dialects:** a file can be for one region (es-MX). The keyboard's region picks it, or you choose under Dictation
  cleanup when a language has more than one.

### 0007 and 0009: Space bar touch area

`patches/0007-space-bar-touch-area.patch` and `patches/0009-space-bar-keeps-words-whole.patch`. Near-misses on the space
bar used to type the letter above it (usually b):

- **The gap above the space bar types a space.** Stock FUTO gives the gap between the bottom letter row and the space bar
  to the letter above it. Keys above it that aren't letters (shift, digits, symbols) keep their whole area.
- **After a finished word**, the lower part of a letter above the space bar also types a space, if that letter can't
  continue the word. After "the", a low v is a space and a low n is still an n ("then").
- **Letters right beside the space bar count too, after a finished word** (0012), with the half of their key that is nearest
  to it. On the standard layout that is the m on the right, and the x or the z on the left.
- **Letters that continue the word keep their key** (0009). In the middle of a word that includes the gap below them.
  Until rev 13 the lower third of these letters became a space after every finished word, which cut words in two
  ("and" → "a d", "have" → "ha e") where autocorrect couldn't repair them.
- **Names, accents and capitals count too** (0009). The keyboard looks up which letters can come next in the dictionaries.
  Stock FUTO missed words it only has with a capital ("London"), words typed without their accents, and all typing with
  Caps Lock on. This lookup also drives FUTO's "Smart key-hit detection", so other keys are hit better there as well.
- **When nothing is known about the word**, only the first column of the table applies: at the start of a word, right
  after a backspace, in fields without autocorrect, with "Smart key-hit detection" off, while an accessibility service
  is on, and for words in no dictionary.
- **In languages written without spaces**, such as Thai, a finished word doesn't make the space bar's area larger than the
  setting says (0012).
- **Off with TalkBack**, which reads out the key under your finger.
- **Setting:** Settings → Text Prediction → *Space bar touch area*. It only affects the letters right above the space bar
  and, from Small up, the ones beside those.

  | Option | Types a space, unless the letter continues an unfinished word | After a finished word that the letter can't continue |
  |---|---|---|
  | Off | nothing extra | the gap and about 17% of a key (stock FUTO) |
  | Smallest | half the gap | as Off |
  | Smaller | the gap | as Off |
  | Small | the gap | the gap and 25% of a key |
  | Normal (default) | the gap | the gap and 33% of a key |
  | Larger | the gap and 15% of a key | as Normal |
  | Largest | the gap and 30% of a key | as Normal |

  Larger and Largest add spaces at the start of words and split some words ("and" → "a d"). If you still get extra spaces,
  pick Smallest or Off.
- **Token-mix fix (with patch 0001):** a letter key the typing model has no token for (ë or ç next to an English model)
  is dropped from a tap's key mix and the next-nearest key takes its place, as in stock FUTO, instead of keeping an
  empty slot.

### 0010: Autocorrect to a restyled typo

`patches/0010-restyled-autocorrect.patch`. The typing model's suggestions that spell the typed word win over all others,
so that a correctly typed word isn't replaced. Stock FUTO also counted a suggestion that only adds a hyphen or a space or
changes capitals, however unlikely. At the start of a sentence "Atill" became "A-Till" (0.02% likely) instead of "Still"
(74%). Now such a suggestion only counts if the model finds it at least half as likely as its best one. Only adding an
apostrophe ("dont" → "don't") or only changing the first capital ("paris" → "Paris") works as before.

Reported to FUTO as [futo-org/android-keyboard#2431](https://github.com/futo-org/android-keyboard/issues/2431).

### 0011: Typos the keyboard has learned

`patches/0011-learned-typos.patch`. The keyboard learns every word you type, typos included, and normally stops correcting a
word once you've typed it twice after the same word. That protects your own words, but in stock FUTO a typo you left in
twice was no longer corrected there. Now a word like that still gets corrected when all of this is true:

- It is in none of your dictionaries (the ones for your languages and the personal dictionary).
- It is one slip away from a word in a language dictionary: a letter missing, an extra or wrong letter from the same or a
  touching key, a missing or wrong accent, a missing or extra apostrophe, or two letters swapped. Both words have at least
  three letters, unless only the apostrophe is wrong.
- You have typed that other word at least three times as often.
- You have typed the word itself fewer than six times. After that it counts as yours and is never autocorrected.

It is then corrected to that word, or to the right spelling if it's a misspelling the dictionary knows, such as alot, or if only
the apostrophe is wrong.

If you've typed no such word that often, your word is left alone where you've used it before, as in stock FUTO. After another
word it can still be corrected until you've typed it six times, but only to such a right spelling or to a word that is one
letter off. Stock FUTO also picks words that are further off. That fixes a few more misspellings, such as tommorow, but it
also replaces many of your own words.

**If it corrects a word you meant,** tap your spelling in the suggestion bar, or press backspace right after the space and
type on. Doing that once counts as typing the word six times. This only works where the keyboard may learn, so not in
private fields, with personalized suggestions off, or for words blocked as offensive. Words typed by swiping work as before.

### 0012: Missed spaces

`patches/0012-missed-spaces.patch`. A space that lands on a letter joins two words: "thebcat", "getbgoing". Stock FUTO often
found the right words, but then preferred a single word from the typing model ("getting"), and it stopped correcting a joined
word once you'd typed it twice. Now autocorrect puts the space back when all of this is true:

- **The tap was close enough to the space bar:** in the gap above it or on the lower nine tenths of a letter key, and at most
  one key to the side.
- **What's left are words you could have meant:** reasonably common in your language dictionaries, in your personal
  dictionary, or typed at least six times. Words of one or two letters have to be very common, such as a, I, in or to,
  and words that are all fairly rare aren't separated.
- **The joined word isn't a word itself:** it's in none of your dictionaries and you have typed it fewer than six times.
- **It isn't more likely a typo of one word:** if a word is one letter off and at least as likely as the separate words
  together, autocorrect works as before.

It puts back up to two spaces per word ("inbthebcar" → "in the car"). On a hardware keyboard, which has no tap positions,
and in languages written without spaces, such as Thai, autocorrect works as before.

Some unknown words get split by mistake, such as "basecamp" → "base amp". **To keep a word whole,** press backspace right
after the space and type on, or tap your spelling in the suggestion bar. As with learned typos (0011), once is enough where
the keyboard may learn. Words that autocorrect separated aren't learned, so a mistake you undo leaves nothing behind.

Words and phrases you block are now also left out when they're part of a longer suggestion, with or without capitals. If
offensive words are blocked, autocorrect doesn't separate a word into those either, even if you type them often or added them
to your personal dictionary. FUTO's dictionaries mark offensive words per language and spelling: "john" is marked in the
English one, but the name John is not, so names like that can still appear.

### The build

- **Installs as a separate app:** `org.futo.inputmethod.latin.polyglot`, named "FUTO Keyboard Polyglot", next to the
  official app. Pick it in Android's keyboard settings.
- **Turns off FUTO's own update check,** because updates come from this repo.

## Training models for your language

See [`training/README.md`](training/README.md). Each component has its own guide and a per-language config, with the
Greek and Albanian configs as worked examples:

| Component | Folder | What you get |
|---|---|---|
| Typing model | `training/typing-lm/` | Next-word prediction and autocorrect (`.gguf`) |
| Voice model | `training/voice/` | Whisper fine-tune for voice input (`.bin`) |
| Dictionary | `training/dictionary/` | Word list with slang; swear words follow "Block offensive words" (`.dict`) |
| Cleanup model | `training/cleanup-lm/` | Dictation cleanup LLM (`.gguf`) |

## How builds happen

`.github/workflows/build.yml` runs daily and builds every new upstream **stable** release once, skipping `-rc` builds:

1. Fetches FUTO's source at the release tag.
2. Applies `patches/*.patch`.
3. Builds and signs the APK with the repo's key (the `KEYSTORE_B64`, `KEYSTORE_PASSWORD` and `KEY_ALIAS` secrets).
4. Publishes a release named `<upstream>-polyglot.<rev>`.

It also rebuilds when the patches change, which bumps `<rev>`, or by hand under Actions → "Build patched FUTO
Keyboard" → Run workflow. `tools/mac-build.sh <tag>` does the same build locally.

**If FUTO changes the code so a patch no longer applies, the run fails and GitHub emails the repo owner.** Nothing is
published, so phones stay on the last working build.

## Installing and updating with Obtainium

Tap on the phone: https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/armandodollia/futo-keyboard-polyglot

Or, in Obtainium: Add App → `https://github.com/armandodollia/futo-keyboard-polyglot` → Add. No token is needed.
Keep "Include prereleases" off. Each release has one APK plus a `.sha256` checksum.

The signing key never changes. Updates only install over a build signed with the same key, which is why builds
from anywhere else, including FUTO's own APK, install as a separate app rather than as an update.

Releases up to `0.1.30-greek.4` were built as "FUTO Keyboard (Greek patch)" (`org.futo.inputmethod.latin.greek`).
That app doesn't update to Polyglot: install Polyglot, re-import your models and dictionaries, then uninstall the old
app.
