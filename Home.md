Welcome to the osx-setup wiki!

# HOW-TOs & explanations:

# 1. How to Update macOS From the Command Line
TAKEN from https://www.macrumors.com/how-to/update-macos-terminal-command/
CHECK ALSO: https://www.reddit.com/r/apple/comments/6obcur/lpt_update_your_mac_with_the_softwareupdate/


`softwareupdate -l `

Wait as your Mac searches Apple's servers for any macOS software updates currently available for your system. If no updates are available, you'll be returned to the command prompt.

Now let's take a look at the command's output. Available updates always appear as items in a list. In our example, only one update is available at this time, but every item follows the same format, as shown: 

The asterisked line denotes the individual software update package that's available for your Mac to download. This line is also known as the identifier. 


The second line offers a more detailed description of the update, including the version number (usually in brackets) and the download file size in kilobytes. [Recommended] means the update is recommended for all users, and [restart] indicates that your Mac needs to reboot for installation to complete. 

To download and install a specific update in the list, use the following format, but replacing NAME with the update's identifier: 

`softwareupdate -i NAME `

Or: 

`softwareupdate --install NAME `

Note that if the package name you’re trying to install has spaces in it, you'll need to enclose the whole thing in single quotes. So for example: 

`softwareupdate --install 'macOS High Sierra 10.13.3 Supplemental Update-' `

Also, be alert for spaces at the end of the package names. If present, they also need to be included within the quotes. 

Moving on, to download a specific update for your system without also installing it then and there, you can use: 

`softwareupdate -d NAME `

Updates downloaded in this way can be subsequently installed with the same -i or --install command above, or even through the Mac App Store. These updates are downloaded to a folder located in /Library/Updates, but they aren't designed to be installed by double-clicking the packages in that directory. You'll need to use the --install command or visit the Mac App Store to actually initiate the install. 

Lastly, to download and install all available updates for your system, type the command: 

`softwareupdate -i -a `

Using these commands, you'll be able to leave the update to download and continue to install in the background while you get on with other things. All being well, Terminal will eventually prompt you to restart your machine manually so that the full installation procedure can complete. (Note that the softwareupdate utility requires admin authentication for all commands except the -l or -list command. If you run softwareupdate as a normal admin user, you will be prompted for a password where required.) 


As some users will no doubt be aware, there are several additional options that can be used in conjunction with the softwareupdate utility. For example, -schedule on/off enables/disables your Mac's scheduled background check for updates. More adventurous readers can use man softwareupdate and softwareupdate -h for a summary list of commands.


# 2. Installing Xcode Command Line Tools

`xcode-select --install`

## Best way to check in bash if Command Line Tools are installed?
from [https://apple.stackexchange.com/a/219508](https://apple.stackexchange.com/a/219508)
```bash
if type xcode-select >&- && xpath=$( xcode-select --print-path ) &&
   test -d "${xpath}" && test -x "${xpath}" ; then
   #... is correctly installed
else
   #... isn't correctly installed
fi`
````
Strangely, the `--print-path` isn't documented in old Xcode versions but is working as `-print-path`. On the other hand, the `-p` option doesn't have this compatibility.

### Also
from https://github.com/xamarin/xamarin-macios/issues/3908#issuecomment-380015642


### Command line tools installer Script (TO REVIEW)
https://derflounder.wordpress.com/2018/06/10/updated-xcode-command-line-tools-installer-script-now-available/


# Dealing with Apps...

## how to automate app installation?
* Homebrew 
* Homebrew Cask
* MAS - Mac App Store command line interface
https://github.com/mas-cli/mas


# HOMEBREW

## How to tell if homebrew is installed on Mac OS X
taken from https://stackoverflow.com/a/21655733

The standard way of figuring out if something is installed is to use which.

If brew is installed.

```bash
>>> which brew
/usr/local/bin/brew
```

If brew is not installed.

```bash
>>> which brew
brew not found
```

**Note**: The "not installed" message depends on your shell. zsh is shown above. **bash will just not print anything**. csh will say brew: Command not found. In the "installed" case, all shells will print the path.)
It works with all command line programs. Try which grep or which python. Since it tells you the program that you're running, it's helpful when debugging as well.


## also: 
https://stackoverflow.com/a/21578045 (probably more efficient & shell independent)

`brew help`. If brew is there, you get output. If not, you get 'command not found'. If you need to check in a script, you can work out how to redirect output and check $?.