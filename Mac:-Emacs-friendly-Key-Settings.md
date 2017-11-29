This page is a collection of tools/hints to use command/meta key conflict in Mac.

Personally, I use Meta key a lot.  That's because I use Emacs regularly, and default key binding of bash is also Emacs friendly. 

## Terminals.

Most Mac terminal emulators provide a feature called 'Use Option as Meta key'.  I don't like it.  The reason is that in most modern keyboard, Left Option key is located in left side of Left Command key, which is very unhandy to press with other keys.  Try Option-f or Option-b, you'll know what I mean.

I experimented with various terminal emulators, such as Terminal.app, Iterm2, etc. But I couldn't find any clean solutions.

Specifically, what I really want to do is all of these:

* First, OPTION key is almost useless in terminal emulators.  It may be used as some shortcut keys, but I don't use any of shortcuts.
* Use COMMAND keys as META keys;  Most terminal emulators do not provide this feature.
* If I use COMMAND keys as META keys, there is no way to send COMMAND keystroke; so make OPTION keys and COMMAND keys.
* These will create other problems.
  * COMMAND-TAB (switching applications) will no longer work.  You need to press OPTION-TAB since OPTION behaves as a COMMAND key.
  * COMMAND-~ (switching applications) will no longer work.  You need to press OPTION-~ since OPTION behaves as a COMMAND key.

[Karabiner-Elements](https://pqrs.org/osx/karabiner/) provides a solution to resolve all these problems.  With custom rules that I created, it allows following actions

* If the terminal emulators has the input focus:
  * When COMMAND key stroke detected, send OPTION key stroke.
  * When OPTION-TAB key stroke detected, send COMMAND-TAB stroke.
  * When OPTOIN-~ key stroke detected, send COMMAND-~ stroke.

Then, I use a feature *Use OPTION as META key* of terminal emulators.  DONE!

Now, when I press COMMAND-f,  Karabiner will translate the event to OPTION-f, and by *Use OPTION as META key* feature, it will send META-f to the bash.   In addition to this, if I press COMMAND-TAB, Karabiner will translate to OPTION-TAB event, and Karabiner again will translate to COMMAND-TAB event, which is *switching applications*.

### Karabiner
* This package contains `.config/karabiner/karabiner.json`, which should be installed `$HOME/.config/karabiner/karabiner.json`.
* Once installed, run Karabiner-Element,
* Go to [Preferences...]->[Complex Modifications], and make sure following rules enabled:
  * Swap Option key and Command key in Terminal/iTerm2
 
### Terminal.app configuration

* Goto [Terminal]->[Preferences...]->[Profiles], then select the profile you want.
* Check *Use Option as Meta key*.

### iTerm2 configuration

* Goto [iTerm2]->[Preferences...]->[Profiles], then select the profile you want,
* Select [Keys], and Check Left OPTION key to *ESC+*
* Be sure not to remap anything in [iTerm2]->[Preferences...]->[Keys] regarding Left OPTION and Left COMMAND.
