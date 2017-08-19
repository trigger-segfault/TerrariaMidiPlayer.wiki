# **Instrument Explanation**
Below are all of Terraria's musical instruments.<br>The Axe is the only instrument where you cannot control which note plays.

-|M.Harp|Harp|Bell|The Axe
:---|:---|:---|:---|:---|
**Instruments:**|[![Magical Harp](http://i.imgur.com/7KgTMje.png)](https://terraria.gamepedia.com/Magical_Harp)|[![Harp](http://i.imgur.com/rEzFFch.png)](https://terraria.gamepedia.com/Harp)|[![Bell](http://i.imgur.com/ALjb0QO.png)](https://terraria.gamepedia.com/Bell)|[![The Axe](http://i.imgur.com/cFfDRza.png)](https://terraria.gamepedia.com/The_Axe)

***

## Explanation
The output pitch of each instrument is relative to the distance from the player to the mouse. The farther from the player, the higher the pitch. A difference of 1/48 of the screen height equals an interval of one semitone. I.E. from C to C# or E to F.  Each instrument has a range of two full octaves with an extra C. (From C4 to C6, the Bell uses different octaves)

### Notes
* The calculation using screen height does not switch to screen width when the window is thinner than its height.
* The center of the player is adjusted when mounted so that must be accounted for when playing instruments.
* There is a slight pause before playing a note from when you click, the click position is also attached to the world map and not the screen. Thusly, moving around while playing an instrument will produce off-pitch notes.
* The screen offset at the world borders changes the player center onscreen, thus effecting where you need to click to produce the correct note.

## Terraria's Musical Range
Terraria's harp starts at middle C (C4) and ends at C6, but for simplicity's sake, Terraria Midi Player treats all instrument ranges as C0 to C2. While playing a midi, any note that is out of range, will be shifted to the nearest octave.

<table><tr>
  <th>Octave 0</th>
  <td>C0</td>
  <td>C#0<br>D♭0</td>
  <td>D0</td>
  <td>D#0<br>E♭0</td>
  <td>E0</td>
  <td>F0</td>
  <td>F#0<br>G♭0</td>
  <td>G0</td>
  <td>G#0<br>A♭0</td>
  <td>A0</td>
  <td>A#0<br>B♭0</td>
  <td>B0</td>
</tr><tr>
  <th>Octave 1</th>
  <td>C1</td>
  <td>C#1<br>D♭1</td>
  <td>D1</td>
  <td>D#1<br>E♭1</td>
  <td>E1</td>
  <td>F1</td>
  <td>F#1<br>G♭1</td>
  <td>G1</td>
  <td>G#1<br>A♭1</td>
  <td>A1</td>
  <td>A#1<br>B♭1</td>
  <td>B1</td>
</tr><tr>
  <th>Octave 2</th>
  <td>C2</td>
</tr></table>

The `Octave Offset` setting for each midi track is used to set what real octave Terraria Midi Player treats as what octave in Terraria. Terraria Midi Player estimates each octave offset when you load a new midi, but you may also change it manually. You can also use the `Note Offset` setting to shift the notes into the correct range to fit between C0 and C2.

***

## Mount Offsets
Mount offsets are needed in order to calculate the new center of the player when producing notes. The offsets are listed in 1x1 pixels, not Terraria's 2x2 pixels. Although the offsets may look different than what's listed relative to the player position, the real offset is visible by the position of the Magical Harp when held. Use the `Mounted` and `Mount Selection` settings in order to adjust for your situation. If you have your Terraria Midi Player `Mount Keybind` set to the same keybind as in-game, then it should adjust automatically.

Mount|Off|Mount|Off|Mount|Off|Mount|Off
:---|:---|:---|:---|:---|:---|:---|:---|
[![](https://terraria.gamepedia.com/media/terraria.gamepedia.com/2/20/Mount_Bunny.png?version=51dfdd6bd3ef84ca93308e113ea006df)](https://terraria.gamepedia.com/Fuzzy_Carrot)|17|[![](https://terraria.gamepedia.com/media/terraria.gamepedia.com/9/99/Mount_Slime.png)](https://terraria.gamepedia.com/Slimy_Saddle)|15|[![](https://terraria.gamepedia.com/media/terraria.gamepedia.com/b/b4/Mount_Bee.png)](https://terraria.gamepedia.com/Honeyed_Goggles)|12|[![](https://terraria.gamepedia.com/media/terraria.gamepedia.com/1/1e/Mount_Turtle.png)](https://terraria.gamepedia.com/Hardy_Saddle)|20
[![](https://terraria.gamepedia.com/media/terraria.gamepedia.com/e/e9/Mount_Basilisk.png)](https://terraria.gamepedia.com/Basilisk_Mount)|6|[![](https://terraria.gamepedia.com/media/terraria.gamepedia.com/d/d9/Mount_Unicorn.png)](https://terraria.gamepedia.com/Unicorn_Mount)|27|[![](https://terraria.gamepedia.com/media/terraria.gamepedia.com/7/7c/Rudolph.png)](https://terraria.gamepedia.com/Rudolph_Mount)|13|[![](https://terraria.gamepedia.com/media/terraria.gamepedia.com/9/92/Mount_Pigron.png)](https://terraria.gamepedia.com/Pigron_Mount)|15
[![](https://terraria.gamepedia.com/media/terraria.gamepedia.com/8/86/Cute_Fishron.png)](https://terraria.gamepedia.com/Cute_Fishron)|11|[![](https://terraria.gamepedia.com/media/terraria.gamepedia.com/c/c4/Scutlix_Mount.png)](https://terraria.gamepedia.com/Scutlix_Mount)|12|[![](https://terraria.gamepedia.com/media/terraria.gamepedia.com/9/9e/UFO_Mount.png)](https://terraria.gamepedia.com/UFO_Mount)|12|[![](https://terraria.gamepedia.com/media/terraria.gamepedia.com/b/b5/Drill_Mount.png)](https://terraria.gamepedia.com/Drill_Mount)|*N/A*