Welcome to the osx-setup wiki!


How to Update macOS From the Command Line
TAKEN from https://www.macrumors.com/how-to/update-macos-terminal-command/

softwareupdate -l 

Wait as your Mac searches Apple's servers for any macOS software updates currently available for your system. If no updates are available, you'll be returned to the command prompt.

Now let's take a look at the command's output. Available updates always appear as items in a list. In our example, only one update is available at this time, but every item follows the same format, as shown: 

The asterisked line denotes the individual software update package that's available for your Mac to download. This line is also known as the identifier. 


The second line offers a more detailed description of the update, including the version number (usually in brackets) and the download file size in kilobytes. [Recommended] means the update is recommended for all users, and [restart] indicates that your Mac needs to reboot for installation to complete. 

To download and install a specific update in the list, use the following format, but replacing NAME with the update's identifier: 

softwareupdate -i NAME 

Or: 

softwareupdate --install NAME 

Note that if the package name you’re trying to install has spaces in it, you'll need to enclose the whole thing in single quotes. So for example: 

softwareupdate --install 'macOS High Sierra 10.13.3 Supplemental Update-' 

Also, be alert for spaces at the end of the package names. If present, they also need to be included within the quotes. 

Moving on, to download a specific update for your system without also installing it then and there, you can use: 

softwareupdate -d NAME 

Updates downloaded in this way can be subsequently installed with the same -i or --install command above, or even through the Mac App Store. These updates are downloaded to a folder located in /Library/Updates, but they aren't designed to be installed by double-clicking the packages in that directory. You'll need to use the --install command or visit the Mac App Store to actually initiate the install. 

Lastly, to download and install all available updates for your system, type the command: 

softwareupdate -i -a 

Using these commands, you'll be able to leave the update to download and continue to install in the background while you get on with other things. All being well, Terminal will eventually prompt you to restart your machine manually so that the full installation procedure can complete. (Note that the softwareupdate utility requires admin authentication for all commands except the -l or -list command. If you run softwareupdate as a normal admin user, you will be prompted for a password where required.) 


As some users will no doubt be aware, there are several additional options that can be used in conjunction with the softwareupdate utility. For example, -schedule on/off enables/disables your Mac's scheduled background check for updates. More adventurous readers can use man softwareupdate and softwareupdate -h for a summary list of commands.

