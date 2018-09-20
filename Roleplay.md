This page lists the commands and configuration for the Roleplay plugin.

Roleplay plugin provides a number of features useful for running a discord roleplay, including a dice rolling command, requestable "race" roles and storage for character biography files.

# Configuration
Per-server options:

`race_roles`: A list containing IDs of the selected race roles. Not necessary to edit by hand.  
`allow_race_requesting`: If set to `false`, users will not be able to request a race role.
# Commands
- Roll:
  - Syntax: `Roll (dice expression) [-v/--verbose]`
  - Runs anywhere
  - Description:  
Evaluates the given dice expression and outputs the result. Dice expressions can be written as follows:  
`[number of dice | : to get number]D(number of sides | F for fate dice)[A for advantageous | D for disadvantageous]`  
And supports basic arythmetic such as addition, subtraction, multiplication and division, as well as plain numbers for modifiers.  
Both number of dice and number of sides are capped at 10000. Additionally, the dice must have at least two sides.
  - Examples:  
    - `D6`: simplest roll of a 6-sided dice. Nothing fancy.
    - `2D20`: rolls two 20-sided dice.
    - `4DF+1`: rolls four fate dice, the standard number in fate-based systems, adding 1 as a modifier.
    - `2D6A`: rolls an advantageous 2D6 roll, meaning that it is rolled twice to pick the higher roll.
    - `(D2+1):D6`: will first roll `D2+1`, determining how many D6 to roll - two or three. For when in doubt.
    - `2 * 3D6`: rolls three six-sided dice, then multiplies the result by two.
    - `2 + 2`: adds two and two together.
  - Flags:
    - With `-[-v]erbose` the bot uploads the rolled dice as a text file, for more ridiculous rolls.
- RaceRole:
  - Syntax: `RaceRole [-a/--add (role names, mentions or IDs)] [-r/--remove (role names, metntions or IDs)]`
  - Permissions: `MANAGE_MESSAGES`
  - Description:  
Prints out, adds or removes roles to the list of allowed race roles.
  - Flags:
    - With `-[-a]dd (roles)` RaceRole will attempt to find roles by given names, mentions or IDs and add them to the list of allowed race roles. If a role name has spaces in it, it can be wrapped in quotation marks `"like this"`. If a role name has quotation marks in it, they must be escaped: `\"`.
    - With `-[-r]emove (roles)` RaceRole will, similarly to `-a`, get a list of roles and attempt to remove them from the race list.
- GetRaceRole:
  - Syntax: `GetRaceRole (role)`
  - Description:  
Allows users to request one of the approved race roles to be applied to them.  
A user can only have one race role at a time.  
May be disabled through config.
- ListRaceRoles:
  - Description:  
Lists all available race roles.  
Is disabled if `allow_race_requesting` is set to `false` for the server.
- Bio:
  - Syntax: `Bio (character name) [-s/--set (field) [value]] [-c/--create] [-d/--dump] [-r/--rename (new name)] [--delete]`
  - Runs anywhere
  - Description:  
A multipurpose command for storing, modifying and displaying character biographies.  
Calling the command without any flags will attempt to generate and print an embed with that character bio information in it. It is advised to use short version of the characters name for the bio ID, as calling `bio Robin` is easier than `bio Robin Fairchild`. For the purpose of identifying the bio, the character names are case insensitive.
  - Flags:
    - With `-[-s]et (field) [value]` Bio will attempt to (re)set a given field. Refer to [Bio Format](#character-bio-json-format) for list of fields and their limitations.
    - With `-[-c]reate` Bio will attempt to create a new character with the given name.
    - With `-[-d]ump` Bio will generate a JSON file with all the bio data and upload it. Refer to [Bio Format](#character-bio-json-format).
    - With `-[-r]ename (new name)` Bio will attempt to change the name by which the given bio is referred to.
    - With `--delete` Bio will attempt to delete the specified character bio.
- ListBios:
  - Syntax: `ListBios [user]`
  - Description:  
Generates and prints a list of bios belonging to the given user or of all bios in the database.
- UploadBio:
  - Syntax: `UploadBio [json code block]`
  - Description:
Parses an uploaded JSON file or a JSON code block from the message, attempting to get bio information out of it and create/update a character with the given data. 
To use, simply attach the file to the message (or type the `UploadBio` command in the discords upload dialogue), or attach the JSON data to the message in a codeblock as follows: Uploadbio \`\`\`json_object_here\`\`\`.  
Refer to Refer to [Bio Format](#character-bio-json-format), or to output of `Bio (name) --dump`.

# Character Bio JSON format

```json
{
	"name": "the id of the bio, the name by which you refer to the bio through the command. Limit 64 characters",
	"race": "if is string is equal to the name of one of the race roles, will set the embed colour. Limit 64 characters.",
	"gender": "You may notice it is not a bool. Limit 64 characters.",
	"height": "Be a cool individual and supply *both* units of measurement. Limit 64 characters.",
	"age": "Limit 64 characters.",
	"theme": "A link to a music theme of your character. Youtube or otherwise. ",
	"link": "A link to an extended version of the bio.",
	"image": "A link to an image you wish to include. Only one, yes.",
	"appearance": "These accept discord markdown formatting, by the way. Limit 1024 characters.",
	"backstory": "If you wish to use newlines or quotations inside these, you must escape them: \n for newlines and \" or for quotations. Limit 1024 characters.",
	"equipment": "When in doubt, use https://jsonlint.com/ to validate your json.",
	"skills": "Basic reading comprehension is nice to have, aint it.",
	"personality": "Frisky",
	"interests": "Writing documentation",
	"fullname": "This is the full name of your character, and also the field that will be set when you use 'bio name -s name thing'"
}
```

An example bio may look as follows:

```json
{
  "name": "example",
  "race": "Ball Python",
  "gender": "Identifies as a danger noodle.",
  "appearance": "Exemplar.",
  "backstory": "This noodle has dark and mysterious past.",
  "height": "long",
  "age": "sufficient",
  "theme": "",
  "link": "",
  "image": "",
  "equipment": "Boopable snoot and a tail.",
  "skills": "Slithering, periscoping, mlemming, nomming.",
  "personality": "A bowl of noodles, warm and cuddly.",
  "interests": "Mice, warm things.",
  "fullname": "Example von Example"
}
```

An empty bio:

```json
{
  "name": "empty",
  "race": "undefined",
  "gender": "undefined",
  "appearance": "undefined",
  "backstory": "undefined",
  "height": "",
  "age": "",
  "theme": "",
  "link": "",
  "image": "",
  "equipment": "",
  "skills": "",
  "personality": "",
  "interests": "",
  "fullname": ""
}
```