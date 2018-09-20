This page lists the commands and configuration for the Levelling plugin.

Levelling plugin provides the functionality to track cumulative user activity, through granting every user a certain amount of `XP` per message posted.

The amount of XP is determined based on the message length according to the function `(xp_max - xp_min) * ((length - low_cutoff) / (2000 - low_cutoff)) + xp_min`, and is given for each message made in a channel not in `no_xp` category.

# Configuration
Per-server options:

`low_cutoff`: Determines the minimum length of a message for which xp is awarded.  
`xp_min`: Minimum amount of xp to be given for a valid message, based on length.  
`xp_max`: Maximum amount of xp to be given for a valid message, based on length.  
`skip_missing`: If set to `true`, the members who left the server will not be displayed in xp lists.

Channel categories:

`no_xp`: Adding a channel to this category prevents users from getting xp for speaking there.
# Commands
- ListXP:
  - Syntax: `ListXP [number]`
  - Aliases: `XPLeaderboard`
  - Description:  
Generates and displays a list of users and their current XP, starting from the highest.  
If no number is given, displays top 10 users.
- XP:
  - Syntax: `XP [user]`
  - Aliases: `ShowXP`
  - Description:  
Displays the amount of xp belonging to the specified user.  
If no user is given, displays your xp.
- EvalXP:
  - Syntax: `EvalXP [depth]`
  - Permissions: `MANAGE_GUILD`
  - Description:  
Processes the message history in all avaliable channels, granting members xp.  
`depth` argument determines how far into the history the bot will look. If not given, the bot will process *all* history.  
Useful for keeping xp consistent after changes to setting, use after clearing xp table.
***WARNING: VERY SLOW.***
- NukeXP:
  - Syntax: `NukeXP [user]`
  - Permissions: `MANAGE_GUILD`
  - Description:  
Permanently resets XP of the entire server or the given user to 0.
- XPConfig:
  - Syntax: `XPConfig [(option) (value)]`
  - Aliases: `XPSettings`
  - Permissions: `MANAGE_GUILD`
  - Description:  
A command to ease the process of setting up the plugin.  
If called with no argument, displays the current configuration in a user-friendly manner.  
Otherwise, requires one of the following option-value pairs:
    - `missing`: expects a positive or negative value and sets the `ignore_missing` parameter.
    - `low_cutoff`: expects an integer value to determine the minimal message length. Keep in mind that messages top out at 2000.
    - `xp_min`: expects an integer value to determine the minimum amount of xp to grant.
    - `xp_max`: expects an integer value to determine the maximum amount of xp to grant.