`data/IB/{lang}/skillData.json`

The outer structure of skill data is one big object with keys for each skill ID. For example, Poison Resistance, skill ID 1, is found at key "1". It is good to note that here, javascript implicitly converts int to string, so you can freely enter with an integer-valued variable.

Each entry has the following values:
* Name: (string) Skill name.
* Desc: (string) Skill description, level-agnostic and does not mention values.
* Max: (int) Max level of skill, without considering skill secrets.
* Params: (array containing arrays of 5 ints each) In each sub-array, the first value is the skill's level, and the values to its right are the parameters associated with that level. These are ordered by level.
    * For example, the skill Agitator's Params[0] is [1, 4, 5, 0, 0], and Params[1] is [2, 8, 5, 0, 0].
* Unlock (optional): (array of int) Only present in skills with an associated skill secret. Contains the skill IDs of the skills which activate the secret.
* MaxSecret (optional): (int) Only present in skills with an associated skill secret. Max level of skill with the skill secret activated.

