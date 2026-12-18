A smaller update than 4.0, and mostly about the things you touch every day: how a tap feels, what happens between two tracks, and how reliably a DAC stays fed.

## Velvet Blur, three ways

- **Off, Light and Full**, instead of a switch. Light is what 4.0 shipped; Full renders at native resolution for cleaner edges on fine text
- The card says what the blur costs, and the choice is remembered

## Between two tracks

- **A track that simply ends now runs into the next one clean.** The fade belongs to changes you make, not to the track running out
- A manual change still fades the outgoing track out, and the incoming one starts at its own level rather than climbing from silence

## Open with

- **Hexa now appears in the share and open-with lists** for audio files. A file handed over from another app plays straight away as a queue of one, and your library is left alone
- A file opened that way no longer lights up the Unknown album card

## A queue that stays where you put it

- **Removing a track above the one playing no longer sends playback back to it.** An edit to the queue now clears whatever the engine had prepared, and saves the session to match
- A queue with the same track twice plays through in order rather than jumping to an earlier copy

## A steadier DAC

- **DoP keeps its marker through a gap.** Silence padding continues the sequence the last real frame left instead of restarting it, so a DAC does not read a malformed frame
- **The next track arrives with its opening frames already decoded**, so a handoff starts full instead of empty
- DoP reports the end of a track properly, after draining what it queued

## Snappier where it counts

- **Two file reads left the interface thread.** The DSD sniff that ran on every track change and the session save that ran every couple of seconds both happen off it now, so taps and transitions are no longer waiting behind them
- The home tile dips once instead of twice, since it had two press handlers on the same tap
- The parametric EQ is properly locked while the EQ is off, gestures included
- The caret handle in Search no longer stays behind over other screens once the keyboard is down

## Logs, when something is wrong

- **Diagnostics can write a log to Downloads.** One tap, a timestamped file, with the build, device and Android version at the top and everything Hexa logged in the session below it

`Hexa_v4.1.0-Euthymia.apk` — 16427732 bytes

```
SHA-256  3528ec59e4f9ca564a14a91b200b4f0729eaae940a83ba000000b5aa95a40800
```

