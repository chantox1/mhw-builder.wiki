`data/IB/{lang}/Armor.json`

The object contains a single key, "armors", which is an array of entries. The index of each entry corresponds to its ID. In the future, this outer structure may change to something more akin to that of skill data.

Each entry has the following values:
* Name: (string) Name of armor
* Rarity: (int) Armor rarity. Unlike how MHW handles it internally, this value is in the range {1, 12}, as you would see in the UI.
* Type: (int) Armor piece's type, in range {0, 5}. These are, respectively, head, chest, arms, waist, legs, and charm.
* Stats: (array of int) Defense values. Contains regular defense, followed by fire, water, ice, thunder, and dragon, in that order.
* SetSkill: (int) Skill id of set skill. 0 if not present. This is essentially equivalent to having 1 level of whatever the set skill is on each piece.
* Skills: (array containing arrays of 2 ints each) Includes up to 3 integer pairs. The first value in each pair is the skill ID, and the second is the level.
* Slots: (array of int) Up to 3 values; each one represents slot size in the range {1, 4}.

When dealing with equipped armor in the site, we make one small exception to this format. When a deco is equipped, the armor's slot is replaced by an object {Size, Deco}. _Size_ represents the slot's size and is thus the previous value stored in the slots, meanwhile _Deco_ is itself an object representing the full data of the equipped deco.