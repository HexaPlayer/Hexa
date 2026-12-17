The biggest update Hexa has had. Almost everything below was rebuilt rather than adjusted.

## Your DAC, driven properly

Five output modes — Direct, MMAP Exclusive, AudioTrack, AAudio Shared and USB Exclusive. Each one matches the rate and depth your DAC actually accepts, greys out what it does not, and falls back to the nearest supported rather than refusing to play.

## Volume that reaches the DAC

- **Two types, on the card.** Software scales the signal before it reaches the DAC; Hardware uses the DAC's own volume control
- **Hardware needs USB Exclusive** and a DAC that reports a control — where it does not, Hexa stays on Software rather than pretending
- **Remembered per DAC**, level and type together, so each device comes back the way you left it; one you have never used starts at 30 %
- **DSD always uses the DAC's volume**, since a DSD stream is never scaled
- **A volume bar of its own in USB Exclusive**, because Android's volume cannot reach a USB DAC
- **Even steps in loudness** rather than in numbers, so the slider feels the same at the bottom as at the top

## DSD, three ways

- **Remaster** decodes to PCM and takes it to the highest 44.1 family rate the output accepts, landing on the nearest rate in the family rather than an odd one
- **DoP** packs the DSD bits into PCM frames the DAC will take, and is only offered for an alternate that justifies it
- **Native** sends raw DSD to the DAC on its own alternate — DSD never rides a PCM alternate
- A DAC that declares DSD becomes the default for it; a force switch covers hardware that plays DSD without saying so, and it really forces rather than remasters
- **Multichannel DSD** folds to PCM through the same stage that folds PCM, on native too
- **DSD is never scaled**: volume comes from the DAC, which is the only place it can come from
- The player names what is playing — DSD128 and 1-bit, not the PCM rate behind it — and says DoP when it is DoP

## No silence between tracks

Gapless playback: the next track is opened while the current one still plays, so an album runs as an album.

## A player screen, rebuilt

A backdrop drawn from the cover's own colours, a seek bar that follows the finger, and transport that gets out of the way. The queue is switchable, the track's own actions are one tap away, and a sleep timer sits where you expect it.

The mini player answers a thumb: tap it and it expands into the player, or swipe it left and right to skip to the next or previous track without opening anything.

## Lyrics, line by line

- Word-synced timing where the file carries it, line-synced where it does not, and a plain list when there is no timing at all
- The line being sung stays lit while the rest fade with distance, and a word-timed line lights as it is sung rather than all at once
- Overlapping lines both stay lit while they overlap, so a line that begins before the last one ends never cuts it short
- A duet is read from the speaker tags and set to its own side, timed or not
- Backing vocals in parentheses sit on their own line, smaller, and stay at a fraction of the shade until they are being sung
- A timing offset for files that drift, adjustable while the track plays
- Lyrics come back to the line they were on after you browse away and return

## A new Home

- A greeting that knows the time of day, over a backdrop taken from your own artwork
- Quick picks: fifteen tracks drawn at random with artist and album variety, filling in as the library is scanned and then holding still, so the row never shuffles under your thumb
- Made for you, a set of mixes rebuilt each day — a daily shuffle, deep cuts, rediscovery, and a rotation of what you actually play
- An album spotlight that changes daily, never repeats an album until it has shown them all, and can be spun by hand for another
- Explore by genre, as cards that open the genre and play it
- Your artists, taken from the ones you play most, shuffled on each cold start
- Most played, and Fresh in your library for what has just arrived
- A library snapshot: how many tracks, how many albums, how many lossless
- Any card starts playing from its play icon, and opens as a playlist from anywhere else — so one tap can do either

## Library, reorganised

Tracks, albums, artists, playlists and folders as their own pages, each returning exactly where you left it. Search splits into its own sections with best matches first. Every section sorts the way you want, and a folder can be hidden without being unscanned. Deleting removes the file and says so when it cannot.

## Velvet Blur

A soft grained blur behind the dock, the mini player and the volume panel. Off by default, since it costs performance — turn it on and the app wears it well.

## Motion

A press that dips under the finger and springs back. Sheets that fade their own scrim, slide up from the handle and drag down to dismiss. Selection actions that rise as the dock drops away.

## The whole chain, visible

An output chain sheet on the player showing every stage from file to DAC — decoder, resampler, fold, mode — with each conversion named as it happens, and the output mode coloured so you can see at a glance what is running.

## Equaliser and DSP

- Graphic and parametric equalisers, side by side, each on its own card
- 10, 15, 20, 25 or 31 bands, each with its own frequency set, down to 20 Hz and up to 20 kHz on the dense ones
- Parametric bands with their own frequency, gain and Q, so a cut can be as narrow or as broad as the room needs
- AutoEq import with a searchable library of published targets, applied in one tap
- A convolution reverb, with the impulse loaded and swapped on its own thread so the player never stutters
- Balance, stereo width, virtualizer and mono
- Pre-amp and headroom gain, so a boosted curve does not clip
- Tempo, with pitch preserved
- Every control on its own card, and every change lands as you make it
- Dolby tracks can skip the effects entirely

## ReplayGain

- Two modes, chosen on the card. **Standard** applies the tags as written, and no tag means no gain
- **Advanced (slower)** measures the file when it carries no tag, and caches the result, so a library of untagged files levels out too
- **Track or album gain.** Album gain keeps an album's relative levels intact, and falls back to the track tag when only that one exists
- **R128 tags honoured**, converted from their -23 LUFS reference rather than treated as ReplayGain numbers
- **Capped so the equaliser cannot clip it**, whatever the tag or the measurement says
- **Per-track analysis** to see what a file actually holds: dynamic range, LUFS, a spectrogram and the level in each band
- **Still applied on Dolby tracks**, so their loudness stays level with everything else even when the effects are skipped

## Decoders, resampling and dithering

- **Two preferences, chosen separately.** Preferred decoder for everything that is not Dolby, and Preferred Dolby decoder
- **FFmpeg reads more formats**; MediaCodec uses the device's own hardware decoder
- **On Dolby, the device's decoder keeps the Atmos object layer** — FFmpeg decodes the channels but drops the objects
- **Changing either reopens the output** at once, so you hear the difference immediately
- **Resampling and dithering inside Hexa**, through SoXR, so the conversion happens in the app rather than in the system mixer
- **Resampling quality — High or Very High.** High is SoX's high-quality recipe; Very High is its very-high one, which costs more and converts cleaner. Only used when the output rate differs from the file's
- **Dithering quality — High or Very High.** High is flat triangular dither; Very High moves that noise out of the midrange, where it is easiest to hear. Only used when the output is narrower than the file
- **Nothing is converted when there is nothing to convert**, and dither follows the depth the DAC actually opened at

## Made to be looked at

A new icon, four fonts, and an accent picker with presets, a colour wheel and a hex field.

---

`Hexa_v4.0-Euthymia.apk` — 16385572 bytes

```
SHA-256  09fbe8db27036e2aa0cde2b2bf25bf233ec5c0b8e84c733737e1030e759c3f33
```


