`data/IB/{lang}/decoData.json`

The object contains a single key, "decos", which is an array of entries. The index of each entry corresponds to its ID. In the future, this outer structure may change to something more akin to that of skill data.

Each entry has the following values:
* Name: (string) Deco name
* Size: (int) Slot capacity
* Skills: (array containing arrays of 2 ints each) Includes up to 3 integer pairs. The first value in each pair is the skill ID, and the second is the level.
* Color: (int) Number representing the decoration's color. Decorations are considered items, and thus share these color codes. No idea what the colors are.