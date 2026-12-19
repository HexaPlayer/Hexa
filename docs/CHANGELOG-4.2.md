Cue sheets, DST-compressed DSD, and a DAC volume that reaches the end of its own range.

## Cue sheets

- **A `.cue` beside its audio becomes real tracks.** One long image splits into the tracks the cue describes, each with the title, performer, genre and year the cue carries
- Playback respects the boundaries — a track starts at its index and stops where the next one begins, so a rip of an album behaves like the album
- The cue is matched to its audio by the `FILE` line, so a folder of rips just works
- Rescanning an unchanged pair costs nothing

## DST-compressed DSD

- **A DSDIFF file whose audio is DST-compressed now plays.** Previously it was refused outright
- The decoder hands back the raw DSD bits, so it reaches the DAC the same way an uncompressed file does — DoP and native both
- Seeking inside one walks the frame headers instead of decoding everything before it, so scrubbing is instant

## DSD, at the edges

- **A DSF file no longer sends its padded tail to the DAC.** The end of the final block is padding, and in 1-bit DSD padding is full-scale, not silence — that was audible as a click at the end of the DSD stream
- A DSDIFF file whose properties sit after its audio chunk now opens
- DSD inside a WavPack container is decoded as DSD rather than being resampled as PCM

## Volume on a USB DAC

- **The whole advertised range is read, not one subrange.** A DAC that splits coarse attenuation from its upper gain was reporting a maximum 12 dB below where it could go
- **Every volume stage is parked open.** A DAC with a digital stage and a headphone-amp stage has two, and the second one was left wherever Android last put it
- When a range can't be read at all, the DAC is set to 0 dB and unmuted instead of being left attenuated
- Only whole frames reach the ring, so a partial write can't shift the stream

## Noise on some USB DACs

- **Some UAC1 DACs declare USB 2.0 in their descriptor.** They were taken at their word, so the stream ran on a 125 µs frame instead of the 1 ms one the DAC expects — an eighth of the audio, which is loud static rather than music
- The audio class version was read from the wrong byte, so these DACs were treated as class 2 and their volume and mute controls were looked up in the wrong table — hardware volume was never found and it fell back to software
- The ring only accepts whole frames, so a partial write can never split a sample and shift the stream

## Between two tracks

- **The fade is drained, not cut.** Enough silence is written to flush the ramp past whatever the output still had buffered, which is what made a fade end abruptly
- The incoming track rises rather than starting flat
- A change that needs a different rate keeps the decoder it already opened, so the file isn't probed twice
- A second fade request while one is running is ignored instead of restarting it

## Background playback

- A wake lock is held while playing and released when stopped, so a screen-off session isn't throttled

## Updates

- Hexa checks for a newer release shortly after start and names it in About & Support; the dialog opens the release page and doesn't reappear for a version you've already dismissed

## Under the hood

- A track is opened once instead of three times, which was behind some of the stalls before playback began
- The USB ring is a third of its old depth, so less sits between the decoder and the DAC

`Hexa_v4.2.0.apk` — 16853875 bytes

```
SHA-256  72d2c8d20a3a054785b32e9f3b6e94b9f7fe0aeb5405eeef080f56d84eb38c50
```

