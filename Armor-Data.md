`data/IB/common/armor.json`

Armor is represented by a JSON object with keys for armor pieces by index. For example, Leather Headgear, armor ID 0, is located at key "0". In the site's code, this armor piece might be accessed as `data.armor[0]`.

Each entry has the following values:
* Name: (int) Name of the armor piece as a string id. In code, the string might be obtained as `data.armorNames[a.Name]`, where `a` is a particular piece of armor.
* Rarity: (int) Armor rarity. Unlike how MHW handles it internally, this value is in the range {1, 12}, as you would see in the UI.
* Type: (int) Armor piece's type, in range {0, 5}. These are, respectively, head, chest, arms, waist, legs, and charm.
* Stats: (array of int) Defense values. Contains regular defense, followed by fire, water, ice, thunder, and dragon, in that order.
* SetSkill (optional): (int) Skill id of the armor set's bonus skill, if applicable. This is essentially equivalent to having 1 level of whatever the set skill is on each piece.
* Skills: (array containing arrays of 2 ints each) Includes up to 3 integer pairs. The first value in each pair is the skill ID, and the second is the level.
* Slots: (array of int) Up to 3 values; each one represents slot size in the range {1, 4}.

When dealing with equipped armor in the site, we make one small exception to this format. When a deco is equipped, the armor's slot is replaced by an object {Size, Deco}. `Size` represents the slot's size and is thus the value previously stored in the slot; meanwhile, `Deco` is itself an object representing the full data of the equipped deco.