`data/IB/{lang}/skillData.json`

The outer structure of skill data is one big object with keys for each skill ID. For example, Poison Resistance, skill ID 1, is found at key "1". It is good to note that here, javascript implicitly converts int to string, so you can freely enter with an integer-valued variable.

Each entry has the following values:
* Name: (int) Name of the skill as a string id. In code, the string might be obtained as `data.skillNames[s.Name]`, where `s` is a particular skill.
* Desc: (int) Skill description as a string id. In code, the string might be obtained as `data.skillNames[s.Desc]`, where `s` is a particular skill. These descriptions are level-agnostic.
* Max: (int) Max level of skill, without considering skill secrets.
* Params: (array containing arrays of 5 ints each) In each sub-array, the first value is the skill's level, and the values to its right are the parameters associated with that level. These are ordered by level.
    * For example, the skill Agitator's Params[0] is [1, 4, 5, 0, 0], and Params[1] is [2, 8, 5, 0, 0].
* Unlock (optional): (array containing arrays of 2 ints) Only present in skills with an associated skill secret. Each sub-array contains first the id of a skill used to activate the secret, and second, the level of that skill which is needed to be considered.
* MaxSecret (optional): (int) Only present in skills with an associated skill secret. Max level of skill with the skill secret activated.

