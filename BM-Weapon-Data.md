`data/IB/common/wepData.json`

Weapons are represented by a JSON object, with keys first for weapon type or class, and then for weapon id. For example, the GS weapon "Buster Sword I", id 10, might be accessed in code as `data.weapons[0][10]`, where 0 is the internal id for GS.

Each entry has the following values:
* Name: (int) String id, used to index into the locale file located at `data/IB/{lang}/wepStr.json`
* Rarity: (int) Weapon rarity. Unlike how MHW handles it internally, this value is in the range {1, 12}, as you would see in the UI.
* Damage: (int) Weapon damage or 'true raw'.
* Defense: (int) Bonus defense granted by weapon.
* Affinity: (int) Weapon affinity as a percentage.
* Slots: (array of int) Up to 3 values; each one represents slot size in the range {1, 4}.
* WepVar1: (int) Identifier for a weapon-class-specific attribute.
* WepVar2: (int) Identifier for a weapon-class-specific attribute.
* SharpId: (int) 'Kire' id used to reference the file containing sharpness data, located at `data/IB/common/kire.json`
* SharpNo: (int) Sharpness offset from the kire file. Any given weapon has `150 + 50*SharpNo` base sharpness, out of a maximum possible 400 units.
* Element (optional): (int) Type of element present in the weapon.
* ElementDmg (optional): (int) True element damage present in the weapon.
* HiddenEle (optional): (int) Type of hidden element present in the weapon.
* HiddenEleDmg (optional): (int) True hidden element damage present in the weapon.
* Skill (optional): (int) Id of skill granted by the weapon. Skills on weapons always contribute 1 skill level.
* Safi (optional): (bool) If this key is present, the weapon is a Safi'jiiva weapon, and subject to the awakening system.
* Final (optional): (bool) If this key is present, the weapon is a final upgrade and thus augmentable.
* Unique (optional): (bool) If present and false, the weapon is subject to custom upgrades (as long as the weapon is also a final upgrade).


Weapon Ids are as follows:

0. GS
1. SnS
2. DBs
3. LS
4. Hammer
5. HH
6. Lance
7. GL
8. SA
9. CB
10. IG

See the Armor Data page for exceptions to the format in Slots.