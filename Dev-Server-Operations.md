This guide will assume you already have login information for the server.

## Setting Up
The only thing you need to access the Trollian server is Git Bash, a program that comes prepackaged with Git. You can download it [here](https://git-scm.com/downloads). Default options in the installer should be fine, though it is recommended you choose Nano as the text editor.

## Connecting to the Server
Trollian uses ssh for server access. To connect, open Git Bash and enter the following command, where username is the username you were given for the server.

`ssh username@dev.trollian.space`

You should be prompted about a certificate (accept), and for a password (enter the password you were given).

## Navigating the Server
Upon logging in, you will be taken to your account's home directory. You can view the contents of a directory using the `ls` command, and change directories using the `cd` command. For the most part, you will be working with the live site files, which you can reach using `cd /home/mastodon/live`.

### Useful Tricks
* `ls -a` will also show hidden files.
* `ls -l` will show file details.
* You can combine arguments, such as `ls -al` to show both details and hidden files.
* `cd ..` will move you up one directory level.
* You can chain more than one of these together, such as `cd ../../..` to move up three levels.

## Editing Files
The main text editor used by the mod team is nano. To edit a file using nano, use the command `nano filepath`, where filepath is the path to get to the file. If the file is in your current directory, this will just be the file name (including extension).

Example: `nano app/models/account.rb`

### Exiting Nano
The shortcut for exiting nano is ctrl+x. You will then be prompted to save your changes. If you select yes, you will be prompted to choose where to save them. Just pressing enter here will overwrite the edited file, which is what you'll want to do 99% of the time.

## Copying Files
To copy a file to or from the server, use the scp command. Generally speaking, you will not want to be connected to the server for this. Open up a fresh Git Bash window, and navigate (using `cd`) to the folder on your computer that you want to copy a file from/to.

### Downloading
To download a file, use the following command, where username is the username you were given for the server, and filepath is the path to the file on the server.

`scp username@dev.trollian.space:filepath .`

### Uploading
To upload a file, use the following command, where username is the username you were given for the server, filename is the name of the file you want to upload, and filepath is the path to the folder on the server you want to upload the file to.

`scp filename username@dev.trollian.space:filepath`

### Working with Directories
It is also possible to upload or download an entire folder and all files and folders inside of it. To do so, add the -r argument to scp.

### Examples
* `scp mastodon@dev.trollian.space:/home/mastodon/live/app/models/account.rb .` - Downloading the account.rb file.
* `scp -r mastodon@dev.trollian.space:/home/mastodon/live .` - Downloading the entire live directory. (Don't do this! The directory is huge and will take forever to download.)
* `scp account.rb mastodon@dev.trollian.space:/home/mastodon/live/app/models` - Uploading your local version of the account.rb file to the server.

## Compiling Changes
To properly test changes, you will first need to recompile and restart the site. Enter the following commands, one at a time.

`RAILS_ENV=production bundle exec rails assets:precompile`

`sudo systemctl restart mastodon-*.service`

### Useful Tricks
* To paste something in Git Bash, you can either right click, or press shift+insert.
* To copy something in Git Bash, just highlight it. The last text you highlighted will automatically be placed on your clipboard.
* To reuse or modify a command you've recently entered, press the up arrow key. YOu can use the up and down keys to navigate your command history.

## Testing Changes
After compiling your changes to the site, you can view the results by going to dev.trollian.space in your browser.