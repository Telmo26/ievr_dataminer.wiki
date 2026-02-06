This database stores a lot of data, and everything is numbers. Here is what every field means.

### Index ID

This is the internal ID the game uses to refer to the characters. It differs from the index on Inazugle (Zukan), so do not expect any relation between them. There is an identifier in the files that is closer to the one on Inazugle, but it is still not 1-to-1. Moreover, some valid characters don't have one.

### Name ID

This is the index of the character's name in the game's text databases. From this, to get the actual name of the character you need to go fetch it into the correct text database for your language.

### Description ID

Similarly to the Name ID column, this column is the index of the character's description in the language databases.

### Element

This is pretty self-explanatory, but here is the mapping between the number and the element:
- 1: Wind
- 2: Forest
- 3: Fire
- 4: Mountain

### Main position and alternative position

These are the positions the characters can assume. The main position is the one the character has by default, and the alternative position is the one they can have when changing the path on the Abilearn board. Here is the mapping:
- 1: Goalkeeper
- 2: Forward
- 3: Midfielder
- 4: Defender

### Style

This is the archetype the character belongs to, that is the archetype it is the most likely to appear in when summoned. Here is the mapping:
- 0: Breach
- 1: Counter
- 2: Bond
- 3: Tension
- 4: Rough Play
- 5: Justice

### Series ID

Similarly to the Name ID and Description ID columns, this column is the index of the character's series of origin in the language databases.

### Invalid value

If you ever encounter a character that has one of these fields holding an invalid value, the program failed to parse its information. This often means that the character is not meant to be playable, so you can safely ignore it.
