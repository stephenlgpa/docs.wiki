# Script Structure

## Starting the script

Scripts start with a '*shebang*', denoting which processor to use to run the script.

```
#!/bin/sh        # used for whatever the default shell is on your system
#!/bin/bash      # used for the bash shell (I use this to be explicit)
#!/usr/bin/perl  #may be used for a Perl script if that is where Perl is installed
```

## Comments

Comments are denoted by a hash `#`.

```
# This is a comment. It is ignored.
echo "But this line is not ignored!"
```

## Commands and Spacing

Commands and their arguments must be spaced appropriately. 

- `=` without spaces assigns values: `variable="Hello"`
- `=` with spacing is used in comparison: `if [[ var == "hello" ]]; then...`
- Notice the spacing between `[[` and `var`. This is required because `[` is a command, not just a syntactical character.
- These will be explained more in the relevant pages.

## Script Names and Permissions

Scripts are named anything except built-in command names, with or without a `.sh` suffix.

More importantly, the script must have the `Execute` flag set.

```
# these commands are equivalent
chmod u=wrx,g=wrx,o=r script.sh
chmod 774 script.sh
```

## Scripts Working Like a Built-in Command

Ref: [StackExchange: How to correctly add a path to $PATH](1)

I like typing the script name as a command, so do the following.

Decide where to place scripts to be used as commands (eg. I use `~/bin/`. Paths in $PATH are searched first to last.

```
# to add a path to the end of $PATH
PATH=$PATH:~/bin

# to add a path to the beginning of $PATH
PATH=~/bin:$PATH

# Multiple entries can be added at the same time
# Adds two paths to the beginning of $PATH
PATH=~/bin:~/opt/bin:$PATH
```

Put the line to modify PATH in `~/.profile` (for shells other than bash) or in `~/.bash_profile` (for just bash shells).

## A Script to Deploy Scripts

I create scripts in the `~/Scripts` folder, then use a `deploy` script to add the finished script to `~/bin`. Then I can simply `deploy script.sh` to use it as a command. `deploy` resides in `~/bin`.

```
#!/bin/bash

# deploy.sh
# A script to deploy a script in ~/Scripts to ~/bin
# Stephen Grabner, 2019-07-07
#
# This script checks if a file of the argument's name already exists in ~/bin, moves it to the trash folder if so, then moves the script to ~/bin, removing the .sh extension.

# VARIABLES

msgAbout="\nAbout:\tThis script deploys a test bash script file from ~/Scripts to ~/bin to use as a shell command.\n\nUsage:\tdeploy <filename>\tDeploys the file\n\tdeploy -help\t\tDisplays this help message"

filenameSource=$1

# ARGUMENT CHECKS

# Check if no argument passed, or argument is "-help". If so, show relevant message and exit

if [[ $1 == "" ]]; then
	echo "Error: You need to include a filename from ~/Scripts!"
	echo -e $msgAbout
	exit
fi
	
if [[ $1 == "-help" ]]; then
	echo -e $msgAbout
	exit
fi

# Check if the argument is of the form "filename.sh". If not, add it to the filename.
# Uses glob pattern '*' = any number of characters

if [[ $1 != *.sh ]]; then
	filenameSource="$1.sh"	
#	echo "Test: Using \"${filenameSource}\" as argument"
fi

# Generate the destination filename
# get length of base filename (length of filenameSource - 3 for '.sh')
# 	- length of string using ${#var}
#	- substring using "%.ns" format string for printf where 'n' is $filenameLen

let filenameLen=$(( ${#filenameSource} - 3 ))
# echo "Test: Source filename (- .sh) is $filenameLen characters."
filenameDest=$(printf "%.${filenameLen}s" $filenameSource)
# echo "Test: Destination file: $filenameDest (${#filenameDest})"

# Assume the filename, rather than absolute path, is passed as an argument to script ("file.sh", not "~/dir/file.sh")
# This assumption needs to be changed, as it might not hold, and the script should account for it.

# Check if this file exists in ~/Scripts
# If not, tell user and exit

if [[ -e ~/Scripts/${filenameSource} ]]; then 
	echo "Test: the file \"$filenameSource\" exists in ~/Scripts" &>/dev/null
else
	echo -e  "Error: The file \"$filenameSource\" doesn't exist in ~/Scripts!\nFor now, make sure you are using just the script name rather than it's path. Or perhaps, the file truly doesn't exist!"
	exit
fi

# Check if this file exists in ~/bin
# If so, trash it.

if [[ -e ~/bin/${filenameDest} ]]; then 
#	echo -e "Test: the file \"$filenameDest\" already exists in ~/bin"
	tr ~/bin/$filenameDest &>/dev/null
#	echo -e "Test: Moving previous version of \"~bin/${filenameDest}\" to the Trash"
fi

# Copy our file to ~/bin, and set its execute flag just in case it wasn't set

cp ~/Scripts/$filenameSource ~/bin/$filenameDest
chmod 770 ~/bin/$filenameDest
echo "\"$filenameDest\" is deployed! Use it freely as a shell command."
```

[1]:(https://unix.stackexchange.com/questions/26047/how-to-correctly-add-a-path-to-path#26059)