`data/IB/common/decos.json`

Decos are represented through an array, where the index of each entry corresponds to its ID. In the future, this outer structure may change to something more akin to that of skill data.

Each entry has the following values:
* Name: (string) String id, used to index into the locale file located at `data/IB/{lang}/decoStr.json`
* Size: (int) Slot capacity
* Skills: (array containing arrays of 2 ints each) Includes up to 3 integer pairs. The first value in each pair is the skill ID, and the second is the level.
* Color: (int) Number from 0 to 27 representing the decoration's color. Decorations are considered items, and thus share these color codes. Not all of them are used.  
![decotest](https://user-images.githubusercontent.com/10366615/211222920-d628d36b-4364-43ba-b91c-461b968fa663.png)
