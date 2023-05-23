# MML command list

Below is the list of commands you can use with SuperC.

Be sure not to confuse the capital and lowercase letters.

- [c, d, e, f, g, a, b](#note)
- [l](#len)
- [^](#tie)
- [r](#rest)
- [o](#octave)
- [\>, \<](#octave_ud)
- [B](#pitchbend)
- [T](#tune)
- [E](#echo)
- [F](#fir)
- [#](#system)
	- [\#track](#track)
	- [\#timebase](#timebase)
	- [\#swap\<\>](#swap)
	- [\#tone](#def_tone)
	- [\#drum](#def_drum)
	- [\#macro](#def_macro)
	- [\#reversestereo](#reversestereo)
	- [\#title](#spc_title)
	- [\#game](#spc_game)
	- [\#composer](#spc_composer)
	- [\#dumper](#spc_dumper)
	- [\#comment](#spc_comment)
	- [\#length](#spc_length)
- [%r](#surround)
- [%t](#internal_tune)
- [%T](#absolute_tune)
- [%e](#eon)
- [%m](#pmon)
- [%p](#portament)
- [%d](#don)
- [%v](#tremolo)
- [/](#loop)
- [/\* ... \*/](#comment)
- [//](#line_comment)
- [@](#tone)
- [@@](#internal_tone)
- [p](#panpot)
- [P](#pan_vibration)
- [q](#gatetime)
- [v](#volume)
- [V](gvolume)
- [k](#velocity)
- [m](#modulation)
- [t](#tempo)
- [$\(...\)](#macro)
- [X](#hex)
- [\[ ... \]n](#noname_sub)
- [\*n](#noname_sub_reuse)
- [\(n\)\[ ... \]n](#label_sub)
- [\(n\)n](#label_sub_reuse)
- [!](#stop)

---

## c, d, e, f, g, a, b {#note}

Musical notes. From **c** it goes:
**c**, **d**, **e**, **f**, **g**, **a**, **b**, **c**.

Adding **+** or "#" after a note raises it by a semitone (i.e. makes it sharp).
Conversely, adding **-** lowers it by a semitone (makes it flat).
These cannot be used consecutively, so notes like `c++`, `d--`, and `e+-` will cause an error.

In the example below, both notes are interpreted as **o4 c4**.
	o4
	c+4
	c#4

The same applies to this example.
	o4
	c4
	<b+4

A number after a note indicates its length.
For example, `c4` is a **quarter note C**, `g+16` is a **sixteenth note G**.

Also, by adding a **.** to the end of the number, the note becomes a **dotted note**, adding half of the note length to itself.
For example, `d2.` is a **dotted half-note D**.   

You can add as many dots as you want until the number of ticks added (one unit of time in SuperC) is **indivisible**.
By default, a quarter note is *48 ticks*, so:
c4 = 48ticks (divisible)
c8 = 24ticks (divisible)
c16 = 12ticks (divisible)
c32 = 6ticks (divisible)
c64 = 3 ticks (divisible)
c128 = 1.5ticks**(indivisible)**
So for quarter notes, up to 4 dots *(c4....)* can be added.
The number of ticks for the length of a quarter note can be changed with the **[\#timebase](#timebase)** command described later, so
The number of dots that can be added depends on the value.

It is also possible to specify the note length directly as a duration.
Enter the tick value after adding **=**, like in `c+=48`, to accomplish this.
However, this specification method may impair the maintainability and readability of mml, so use it sparingly.

You can imply the length of a note without the length value as well.
The value specified by the **[l](#len)** command is used as the default note length.

If there is no default length set by the **l** command, the length of the last note is used.
Note that a compilation error will occur if neither of these are present.

## l {#len}

Set the default note length when writing abbreviated note lengths for [note](#note), [tie](#tie), and [rest](#rest).

For example, `l8 cdec4` is interpreted as **c8d8e8c4**.

## ^ {#tie}

Continue playing the previous [note](#note).
`c4^4` sounds the same as **c2**. The duration is specified in the same way note lengths are.

## r {#rest}

Stop for the specified length. 

## o {#octave}

Sets the note octave.

The supported range is 0 to 6.

## \>, \< {#octave_ud}

Raises or lowers the octave of the next note.

By default, the greater than sign (**\>**) is **up one octave** and the less than sign (**\<**) is **down one octave**.

By using the [\#swap\<\>](#swap) command described later, these two roles can be switched.

## B {#pitchbend}

Gradually raises or lowers the pitch of the sound.

Requires three parameters (*B***p1**, **p2**, **p3**).

|Parameter|Content|
|:--|:--|
|p1|Pitch bend delay. Can be between 0 and 255.|
|p2|Pitch bend length. Can be between 0 and 255.|
|p3|Pitch bend amount, in semitones. Can be between -128 and 127.|

For example, `o4 B0,12,12 c4` slides *o4 c* to **o5 c** over **12ticks**.

## T {#tune}

Sets the tuning value of the SPC driver, raising or lowering the global pitch by the specified amount.

Takes one parameter (*T***p1**).

|Parameter|Content|
|:--|:--|
|p1|Tuning amount. Specify a value between -128 and 127.|

## E {#echo}

Configure echo settings.

Requires 3 paramters (*E***p1**,**p2**,**p3**).

|Parameter|Content|
|:--|:--|
|p1|Echo volume. Can be from -128 to 127. 0 is the lowest, 127 is MVOL=EVOL, -1 to -128 is the same with inverse phase.|
|p2|Echo delay value. Can be from 0 to 15. Note that increasing the echo delay also increases the amount of memory occupied by the echo. Each additional EDL increases the amount of memory used by 2048 bytes.
|
|p3|Echo feedback value. Specify in the range from -128 to 127. 0 is the lowest (no feedback), 127 is the highest, -1 to -128 simply inverts phase.|

## F {#fir}

Sets echo FIR filter coefficients. 
Stores the specified parameter as-is in the DSP registers 0FH to 7FH.

Takes 8 parameters (*T***p1**,**p2**,**p3**,**p4**,**p5**,**p6**,**p7**,**p8**).

|Parameter|Content|
|:--|:--|
|p1|FIR filter coefficients stored in DSP:0FH. Can be from -128 to 127.|
|p2|FIR filter coefficients stored in DSP:1FH. Can be from -128 to 127.|
|p3|FIR filter coefficients stored in DSP:2FH. Can be from -128 to 127.|
|p4|FIR filter coefficients stored in DSP:3FH. Can be from -128 to 127.|
|p5|FIR filter coefficients stored in DSP:4FH. Can be from -128 to 127.|
|p6|FIR filter coefficients stored in DSP:5FH. Can be from -128 to 127.|
|p7|FIR filter coefficients stored in DSP:6FH. Can be from -128 to 127.|
|p8|FIR filter coefficients stored in DSP:7FH. Can be from -128 to 127.|

## \# {#system}

Commands starting with **\#** are system commands.
Please note that if it is not at the beginning of the line, a compilation error will occur.

### \#track {#track}

Specifies the track to insert mml data.

As of v0.75, SuperC can use 12 tracks for music, so you can specify a range from 1 to 12.
However, due to the channel limit of the SPC, the maximum number of simultaneous sounds is 8.

SuperC uses a method (commonly known as the *DVA method*) that allocates tracks to empty SPC channels, starting in priority from track 1.
※In addition, due to the specifications of the allocation method, if there are no free SPC channels, even high-priority tracks may not play. Take caution.

### \#timebase {#timebase}

Defines how many ticks a quarter note is.

If not specified, the default number is 48.

In these cases, a quarter note is 24 ticks.

	#timebase 24
	
	#track 1
	V128 v192 t150
	p32 q8 k16
	@@0 l4 cdef

Normally you should not need to use this command, but in slow-paced songs where each note is very long, 
you can use this command to shrink the size of the song.

For example:

	#timebase 24
	V128 v192 t150
	p32 q8 k16
	@@0 l1 cdef

For `l1 cdef`, *\#timebase 48* expands to **c2^2 d2^2 e2^2 f2^2**, whereas
in the case of *\#timebase 24*, it is expanded like **c2 d2 e2 f2** in *\#timebase 48*, and the data size is nearly halved.

### \#swap\<\> {#swap}

Swaps the roles of both [\> and \<](#octave_ud).

When this command is used once, **\>** becomes the **down one octave** command, and **\<** becomes the **up one octave** command.
Use it twice to undo.

### \#tone {#def_tone}

Defines an instrument.

Requires 9 (GAIN mode) or 10 (ADSR mode) parameters.

### \#drum {#def_drum}

Defines a drum instrument.

Requires 12 (GAIN mode) or 13 (ADSR mode) parameters.

### \#macro {#def_macro}

Define a substitute macro.

### \#reversestereo {#reversestereo}

Reverses the left and right positions specified by the p command.

With this command, the panning becomes `(Left) 63 62 ... 33 (Center) 32 ... 1 0 (Right)`.

### \#title {#spc_title}

Set the song name. Enclose it in **"**, like in `#title "foo song"`.

### \#game {#spc_game}

Set the game name. Enclose it in **"**, like in `#game "foo fantasy"`.

### \#composer {#spc_composer}

Set composer. Enclose it in **"**, like in `#composer "foo tarou"`.

### \#dumper {#spc_dumper}

Sets the SPC author. Enclose it in **"**, like in `#dumper "foo hur"`.

### \#comment {#spc_comment}

Adds a comment. Enclose it in **"**, like in `#comment "foo foo..."`.

### \#length {#spc_length}

Set the song length and fade out time.

For example:

	#length 2:30,12000	//Play time: 2:30 / Fade-out: 12000ms(12 seconds)
	
	#length 110,10000	//Play time: 1:40 / Fade-out: 10000ms(10 seconds)
	
	#length 2:10		//Play time: 2:10 / Fade-out: 10000ms(10 seconds、Default value)
	
	#length 50		//Play time: 0:50 / Fade-out: 10000ms(10 seconds、Default value)
	
	#length 0:06,0		//Play time: 0:06 / Fade-out: 0ms(None)
    
If omitted, the default playback time will be 5 minutes and the fade-out will be 10 seconds.

## %r {#surround}

Sets whether to enable or disable reverse phase surround for the panning.

Requires two parameters (*%r***p1**,**p2**).

|Parameter|Content|
|:--|:--|
|p1|Sets whether to invert the phase of the left stereo. *1* is **enabled**, *0* is **disabled**.|
|p2|Sets whether to invert the phase of the right stereo. *1* is **enabled**, *0* is **disabled**.|

## %t {#internal_tune}

Sets the internal tuning value (corrected by the compiler).

This setting is the same as that set by the [\#tone](#def_tone) command.

If placed after the [@](#tone) command, the value set with this command will take precedence.

Requires one parameter (*%t***p1**).

|Parameter|Content|
|:--|:--|
|p1|Sets the internal tuning value that the compiler compensates for. Can be from -128 to 127. |

## %T {#absolute_tune}

Specifies the tuning value of the SPC driver, 
which raises or lowers the pitch by the specified amount, 
relative to the current tuning value.

Takes one paramter (*%T***p1**).

|Paramter|Content|
|:--|:--|
|p1|Specifies the amount to adjust the pitch. Specify a value between -128 and 127. |

For example, the following raises the note by a semitone each time it loops.

	#track 1
	V128 v192 t150
	p32 q8 k16
	@@0 l4 cd / %T1 cdef

## %e {#eon}

Toggles echo on/off for the track.

Requires one parameter (*%e***p1**).

|Paramter|Content|
|:--|:--|
|p1|Sets echo on/off. *1* is **enabled**, *0* is **disabled**.|

Note that the numerical value can be omitted, and if omitted (*%e*), the command will enable echo.

## %m {#pmon}

Toggles track pitch modulation (applied by DSP) on/off.

Takes one paramter (*%e***p1**).

|Paramter|Content|
|:--|:--|
|p1|Enable or disable pitch modulation. *1* is **enabled**, *0* is **disabled**.
|

Note that the numerical value can be omitted, and if omitted (*%m*), the command will enable pitch modulation.

## %p {#portament}

Toggles portamento on/off for the track.
Enabling portamento eliminates key-on/key-off and smoothes the connection between notes.

Takes one paramter (*%p***p1**).

|Parameter|Content|
|:--|:--|
|p1|Enables/disables portamento. *1* is **enabled**, *0* is **disabled**.|

Note that the numerical value can be omitted, and if omitted (*%p*), the command will enable portamento.

## %d {#don}

Toggles drum mode on a track.
If you enable drums instead of normal note commands, drum-specific commands are inserted.

Drum sounds are defined with the [\#drum](#def_drum) command.

Requires one parameter (*%d***p1**).

|Parameter|Content|
|:--|:--|
|p1|Sets drum mode on/off. *1* is **enabled**, *0* is **disabled**.|

Note that the numerical value can be omitted, and if omitted (*%d*), the command will enable drum mode.

## %v {#tremolo}

Sets the track's' tremolo (raises and lowers the volume in small steps).

Takes three parameters (*%v***p1**,**p2**,**p3**).

|Parameter|Content|
|:--|:--|
|p1|Tremolo delay. Can be from 0 to 255.|
|p2|Tremolo frequency (Freq) Specify in the range of 0 to 255.|
|p3|Tremolo depth (Depth) Specify in the range of 0 to 255.|

You can also disable tremolo with `%v0`.

## / {#loop}

Anything after this command is subject to an infinite loop.

If this command is **omitted**, the track **will not loop**.

## /\* ... \*/ {#comment}

Multi-line comment. Anything between **/\*** and **\*/** is treated as a comment and excluded from compilation.

You cannot nest comments \( `/* comment /* nest */ */` \).

## // {#line_comment}

Single-line comment. Comments out any text on the same line after this command.

## @ {#tone}

Select a tone.

The tone used is the tone defined by the [\#tone](#def_tone) command.

## @@ {#internal_tone}

Select a tone from the tone table built into the SPC driver.

As of v0.75, it doesn't work properly because it doesn't have any settings.

## p {#panpot}

Sets the panning, or *panpot*.

Panning is specified in the range 0 to 63.
(Left) 0 to 32 (Center) 33 to 63 (Right).

** However, there is a bug in v0.75 where panning is reversed to right to left. **

This command can take either one (*p***p1**) or two (*p***p1**,**p2**) parameters.

### One parameter

Simply sets the panning.

|Parameter|Content|
|:--|:--|
|p1|Specifies the panning for the track. Can be from 0 to 63.|

### Two parameters

 Changes the panning (pan fade) by the specified number of ticks from the current panning.

|Paramter|Content|
|:--|:--|
|p1|Pan fade duration (Duration). Can be from 0 to 255.|
|p2|Target panning value. Can be from 0 to 63.|


## P {#pan_vibration}

Vibrates the panning at the specified cycle.

Takes two parameters (*P***p1**,**p2**).

|Paramter|Content|
|:--|:--|
|p1|Panning frequency (Freq). Can be from 0 to 255.|
|p2|Panning depth (Depth). You can set it from 0 to 255, but if it is 127 or more, the panning will overflow. The vibrato may overflow from a lesser value as well if the panning is non-centered.|

You can also disable pan vibration by setting it to `P0`.

## q {#gatetime}

Set the gate time percentage.

Takes one parameter (*q***p1**).

|Parameter|Content|
|:--|:--|
|p1|Sets the gate time percentage. Has a range of 1 to 8. Each is as follows. <br>1 ... 12.5%<br>2 ... 25.0%<br>3 ... 37.5%<br>4 ... 50.0%<br>5 ... 62.5%<br>6 . .. 75.0%<br>7 ... 87.5%<br>8 ... 100.0%|

## v {#volume}

Sets the track volume.

Can take either one (*v***p1**) or two (*v***p1**,**p2**) parameters.

### One parameter

Simply sets the volume.
|Parameter|Content|
|:--|:--|
|p1|Sets the track volume. Can be from 0 to 255.|

### Two parameters

Transitions (fade) from the current track volume to the new volume in the specified number of ticks.

|Parameter|Content|
|:--|:--|
|p1|Fade duration (Duration). Can be from 0 to 255.|
|p2|Sets the target volume. Can be from 0 to 255.|


## V {#gvolume}

Sets the global volume.

Can take either one (*V***p1**) or two (*V***p1**,**p2**) parameters.

### One parameter

Simply sets the global volume.

|Parameter|Content|
|:--|:--|
|p1|Sets the global volume. Can be from 0 to 255.|

### Two parameter

Transitions (fade) from the current global volume to the new volume in the specified number of ticks.

|Parameter|Content|
|:--|:--|
|p1|Fade duration (Duration). Can be from 0 to 255.|
|p2|Sets the target volume. Can be from 0 to 255.|


## k {#velocity}

Sets the track's velocity value.

Takes one parameter (*k***p1**).

|Parameter|Content|
|:--|:--|
|p1|Specifies the percentage of gate time. Specify in the range of 1 to 16. Each is as follows. <br>1 ... 6.25%<br>2 ... 12.5%<br>3 ... 18.75%<br>4 ... 25.0%<br>5 ... 31.25%<br>6 . .. 37.5%<br>7 ... 43.75%<br>8 ... 50.0%<br>9 ... 56.25%<br>10 ... 62.5%<br>11 ... 68.75%<br> 12 ... 75.0%<br>13 ... 81.25%<br>14 ... 87.5%<br>15 ... 93.75%<br>16 ... 100.0%|

## m {#modulation}

Sets the track's pitch modulation parameters (raising or lowering the pitch in small steps).

Takes three parameters (*m***p1**, **p2**, **p3**).

|Parameter|Content|
|:--|:--|
|p1|Pitch modulation delay (Delay). Can be from 0 to 255.|
|p2|Pitch modulation frequency (Freq) Can be from 0 to 255.|
|p3|Pitch modulation frequency(Depth) Can be from 0 to 255.|

You can also disable pitch modulation with `m0`.

## t {#tempo}

Set the tempo of the music.

Takes either one (*V***p1**) or two (*V***p1**,**p2**) parameters.

### One parameter

Simply sets the tempo.

|Parameter|Content|
|:--|:--|
|p1|Specifies the tempo. Specify a bpm value between 0 and 600. This value can be the same value even if [timebase](#timebase) is changed.|

### Two parameters

Speeds up or slows down the tempo to the specified value.

|Parameter|Content|
|:--|:--|
|p1|Sets the duration of the transition (Duration). Can be from 0 to 255.|
|p2|Sets the target tempo. Can be from 0 to 600.|


## $(...) {#macro}

Expands the specified macro.

An example is shown below.

	#macro PATTERN1 c4c4
	#macro PATTERN2 c8c8c4
	
	#track 1
		$(PATTERN1) $(PATTERN2)

In this case, the above mml is expanded to `c4c4 c8c8c4`.

However, due to the way the macro expansion method was implemented, the following will result in a compile error.

	#macro MOD_DEPTH 64
	
	#track 1
		m0,11,$(MOD_DEPTH)

In the above case, define `#macro MOD_PATTERN1 m0,11,64` for each command.

## X {#hex}

Enter the sequence command directly.

Using this command is not recommended, as driver specifications may change without notice.

Takes one parameter (*X***p1**).

|Parameter|Content|
|:--|:--|
|p1|Sets the command data value. Can be from 0 to 255 or -128 to 127.|

## [ ... ]n {#noname_sub}

Define an anonymous subroutine, or loop.

This can be used to shrink the size of the music data in cases where a phrase would loop or otherwise be used in multiple places.

For example:

	#track 1
		[c8]8 [g8]8

The above example is interpreted by the SPC driver as `c8c8c8c8c8c8c8c8 g8g8g8g8g8g8g8g8`.

Bass sections and percussion sections can particularly benefit from subroutine usage.

Subroutines, including [labeled subroutine](#label_sub), can only be nested once.

## \*n {#noname_sub_reuse}

This is used when you want to reuse the above [anonymous subroutine](#noname_sub) elsewhere.

For example:

	#track 1
		[c8g8]4
		d8d8d8d8
		*4

The above example is interpreted by the SPC driver as `c8g8c8g8c8g8c8g8 d8d8d8d8 c8g8c8g8c8g8c8g8`.

## (n)[ ... ]n {#label_sub}

Defines a labeled subroutine, which does the same thing as the above [anonymous subroutine](#noname_sub).

Any integer value can be entered inside the brackets \( **\(** and **\)** \).
Other definitions are almost the same as **anonymous subroutines**, so they are omitted here.

As with [anonymous subroutines](#noname_sub), you can nest them only once.

## (n)n {#label_sub_reuse}

Used when you want to reuse a [labeled subroutine](#label_sub).

For example:

	#track 1
		(1)[c8g8]4
		d8d8d8d8
		(1)4

The expansion result by the SPC driver is `c8g8c8g8c8g8c8g8 d8d8d8d8 c8g8c8g8c8g8c8g8`.

## | {#sub_break}

If this command is hit during the final loop of the subroutine, exit the subroutine at that point.

※Note: This command is the |\(pipe\) character, not a l\(lowercase L\).

## ! {#stop}

Compilation ends without reading mml after this command.

If there were no errors prior to the use of this command, everything before it will be compiled.