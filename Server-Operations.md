This guide will assume you already have login information for the server.

# Setting Up
The only thing you need to access the Trollian server is Git Bash, a program that comes prepackaged with Git. You can download it [here](https://git-scm.com/downloads). Default options in the installer should be fine, though it is recommended you choose Nano as the text editor.

# Connecting to the Server
## Logging In
Trollian uses ssh for server access. To connect, open Git Bash and enter the following command, where username is the username you were given for the server.

`ssh username@trollian.space`

You should be prompted about a certificate (accept), and for a password (enter the password you were given).

## Navigating the Server
Upon logging in, you will be taken to your account's home directory. You can view the contents of a directory using the `ls` command, and change directories using the `cd` command. For the most part, you will be working with the live site files, which you can reach using `cd /home/mastodon/live`.

### Useful Tricks
* `ls -a` will also show hidden files.
* `ls -l` will show file details.
* You can combine arguments, such as `ls -al` to show both details and hidden files.
* `cd ..` will move you up one directory level.
* You can chain more than one of these together, such as `cd ../../..` to move up three levels.