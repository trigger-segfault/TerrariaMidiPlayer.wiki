# **Frequently Asked Questions**

### Q: Why do my notes sound off?

**A:** There are a few possible reasons. **(1)** One is that your zoom setting is not exactly at 100%. This can sometimes be changed when pressing the `+` or `-` keys, even when typing. **(2)** Your mounted setting is incorrectly toggled. You may have pressed your mount keybind while typing in multiplayer. **(3)** Your window width is smaller than your window height. Terraria Midi Player does not account for thinner windows. **(4)** You're at a world boundary. The center of the player doesn't move with the screen when at a boundary so Terraria Midi Player can't keep track of it.

### Q: Why is my mounted setting incorrectly toggled?

**A:** Terraria Midi Player assumes that you've switched mounted state every time you press the mount keybind while focused in Terraria. It does not account for pressing the key while typing in multiplayer or dismounted by means other than the keybind.

### Q: Why are my projectiles not being sent in the direction I specified?

**A:** There are two possible reasons for this. **(1)** You're mounted and your angle and range specified can't hit some of the higher notes without changing course. **(2)** You're playing a low C which has a distance of zero from the center of the player so there is no room to change the angle.