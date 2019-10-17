Sound YM2151 (Application "sofex")
Very DX7 like. Simpler envelopes and single LFO. As for code format it seems a nibble for sound and a nibble for note is best with 4 special notes for control of other things. The 16 standard sounds should include enough for simple gaming. Not likely to be top demo music, but compact. So high nibble for note and low for sound used.

The special 4 (notes 12 to 15) (does not follow note value order of registers:

* (12) Set Octave/Set Volume (high bit in instrument nibble if set does all output scaling depending on algorithm), low 3 bits is choice of set bit with 7 being all bits set (this is fast but limited)).
* (13) Set Duration (from 16 beats (max) to ⅛ th beat, plus half again in the set high bit of instrument nibble).
* (14) Silence (from 16 beats to ⅛ th beat, plus half again in the set high bit of instrument nibble), makes gaps easy.
* (15) Extras (with various instrument nibbles) as follows:

* (0) Skip Back Bytes (followed by byte for upto 256 (when zero) loop back), after note end.
* (1) Restart After Sync (for doing it again), next bar.
* (2) Skip Back On Zero (like above but when skip back toggle is zero), flag unique per channel.
* (3) Skip Back On One (like above but when skip back toggle is one).
* (4) SFX Sync (run queued sound FX channel also).
* (5) Stop SFX (stop sound FX channel), with all used off.
* (6) Stop Track SFX (stops track if SFX queued and starts the SFX).
* (7) Stop And Run SFX (stops this and starts that SFX channel).
* (8) Exec (16 bit pointer to code subroutine after register save), useful for game sync.
* (9) All Used Off (turn off all used channels).
* (10) Easy Sync (silence until next following bar, if on bar then silence for one bar).
* (11) Legato (avoid note off and next on by channel flag), if followed by silence or legato (timed nop).
* (12) Set LFO (sets LFO frequency byte), first come first served.
* (13) Set NFQ (sets noise frequency and channel 8 feedback level), useful for adding more random.
* (14) Set Mod (sets LFO AMS/PMS byte), first come first served.
* (15) Random (low nibble for instrument, high nibble except highest bit for octave (restored), highest bit randomised LFO (restored)).

The beginning header of the binary has a total byte count pointer to skip tracks, a track channel use byte, and index pointer from binary start to track channel for used channels for all but the first used channel as that is implicit and an 8 bit tempo of vertical blanks per 1/16 nd note. The first channel used data immediately follows it.

There are also upto 256 sound FX channels, each of which can contain a track. Backing music is one of these channels of upto 8 channel sound. An FX channel can be loaded and either queued or immediately run. The queued state is a boolean which toggles off after the channel is started. Each FX track is stored as a pointer offset after a max FX count byte (except the first implicit start of track), before individual FX track of upto 8 channels.

This is the full load format when prefixed by the 16 instrument information and then envelope information. An instrument is defined by ALG (1), MODSEN (1), MUL (4) and ENV (2, split as 4 nibbles index into 16 envelopes (high first nibble being lowest chip register), indirectly for the TL registers.The total AM level is default, then the PM level is set by 1 byte following them MOD (1, split as 2 nibbles high being C level and low being M level (shared if not direct volume output)). Then 16*4 bytes for 16 envelopes of 4 parameters. A current instrument playing cache with MOD copy from volume (makes volume change easier), saves writing instrument configuration on no change.

The noise generator is always enabled for channel 8. This channel therefore has a different sound for the instrument set. This is intentional and specific sounds are not really defined for it. They might sound quite the same. The LFO is set to triangle always and each instrument controls its own sensitivity to the global set level.

Instrument compromises include all "modulation" using limited envelope total level value of reduced range for compact representation (the algorithm sets PM versus AM), at 3 bits. Output level default is max (AM) and altered by Set Volume. The highest FX number on any of the 8 channels has priority. All algorithms use all "on" oscillators. This should be enough for a good soundtrack.
