# Spell Checker  #

- [Spell Checker](#spell-checker)
  - [Summary](#summary)
  - [Config](#config)


## Summary ##

Find/replace spelling errors in any user modifiable text parameter (Views/Rooms/Areas etc. )

Spell Checker uses the [NHunspell](https://www.nuget.org/packages/NHunspell/) library.

**NOTE**: currently only an Austrlian dictionary is included with the installer. To add others, replace the dictionary files in the install directory (C:\Program Files\SCaddins\SCaddins\etc).


![Main Spell Checker Dialog.](./spell_checker.png "Spell Checker Dialog")


## Config ##

Parameters to ignore can be defined in the options dialog.

Add the whole class name, or a portion of it to skip spell checking. 

![Spell Checker Options.](./spell_checker_options.png "Spell Checker Option Dialog")

