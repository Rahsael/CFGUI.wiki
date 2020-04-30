# Aliases

**Syntax:** 
| Command | Effect |
| ------------ | ----------- |
| alias \<pattern\> \<full command\> | create or modify an alias |
| alias | see and manage existing aliases |
| alias remove \<pattern\> | delete a single alias |
| alias clear_yes | delete all aliases |

| Special characters | Meaning |
| :---: | :--- |
| # | Your input |
| @ | Variable |
| ; or / | Split |
       
Aliases are like shortcuts that allow you to enter a complex command by just typing a few letters. You can make your own using the alias command, and you can even throw in **variables** you create using the **var** command.

## Examples:
**alias heal co 'heal'**

This is the simplest type of alias with no special characters. Entering the alias pattern (heal) will simply output the command (co 'heal'). If you enter another argument after the alias pattern, the alias will tack it onto the end. This can be useful for using the alias on a target.

| Your Input | Output to MUD |
| ------------- | ------------- |
| heal  | co 'heal' |
| heal Joe | co 'heal' Joe |

**alias bt bash @target**

Now we're using a variable. Entering the alias pattern (bt) without another argument, it will default to using the @target variable. In this case, let's say the @target variable is set to "Frank".

However, if you do enter another argument, it will **not** use the @target variable, and will instead use your input.

| Your Input | Output to MUD |
| ------------- | ------------- |
| bt  | bash Frank |
| bt Joe | bash Joe |

**alias aa @action @target**

Building upon the previous example, we could also string together multiple variables. If we set the @action variable to "trip" using: var @action trip, we would be able to do this:

| Your Input | Output to MUD |
| ------------- | ------------- |
| aa  | trip Frank |
| aa giant | bash giant |

**alias gc get # @container;eat #**

Finally, for more complex aliases, you can select where your input goes and enter multiple commands.

The # character translates into whatever you enter after the pattern. The ; character splits your alias into multiple commands. 

So, if @container = "knapsack," **get # @container;eat #** would enter two commands: First, it would get whatever object you specify from your knapsack. Then, it would enter a command to eat that same object.


| Your Input | Output to MUD |
| ------------- | ------------- |
| gc bread | get bread knapsack
| | eat bread |
| gc chicken | get chicken knapsack |
| | eat chicken |
