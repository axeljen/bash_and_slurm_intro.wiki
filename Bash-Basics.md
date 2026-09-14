# Bash Basics

Bash is a command line interface (CLI) that allows you to interact with your computer by typing commands. If you're on a Mac or Linux computer, you can directly open a terminal and you'll be expected to use bash commands to navigate around your computer. If you're on a windows computer, you will not have a bash terminal installed by default, as windows uses a different command line interface. To be able to interact with the terminal, and eventually dardel/other slurm clusters, you'll need to install a separate software if you're on windows. 

Although Mac and Linux users don't really need to install a program since the terminal is readily available to bash away, I strongly advice to do so anyhow. Navigating around the cluster in general, and writing code in particular, will be greatly enhanced with a good so called IDE (integrated development environment). I personally use and recommend [Visual Studio Code](https://code.visualstudio.com/), which is free and available for all platforms. It has a built-in terminal, which is very convenient, and it has a lot of features that make writing code easier. If you want to use Visual Studio Code, you can download it from the link above. If you want to use another IDE, that's fine too.

Whether you're going for an IDE or a standalone terminal, let's open it up and explore a bit. 

Open up your terminal, and follow along by typing or copy-pasting the commands.

When you have your terminal open, it should look something like this:

![Blank Terminal](blank_terminal.png)

The first part you see, ending with a dollar sign ($), is called the prompt. It tells you that the terminal is ready to accept commands. The white square (could look a bit different depending on your terminal) is your cursor. Unlike a regular text editor, you cannot move the cursor around by clicking with your mouse, but instead have to use the arrow keys on your command (there are a few shortcuts to move the cursor faster, but we'll get to that later).


We tell the terminal what we want to do by typing commands. A command is a single word, sometimes followed various arguments/parameters. Let's start with a simple command, `pwd`, which stands for "print working directory". Type it in and hit enter, and it should look something like this:

```
$ pwd
/Users/axeljensen
```

The path `/Users/axeljensen` on your terminal will differ from what you see above, as this is showing the current path where you're currently located. To compare with a graphical user interface, this would be the folder that you currently have open in finder/explorer.

So, in the example above, 'pwd' is the command, and '/Users/axeljensen' is the output of the command. 

Let's try a few more commands. Type in `ls` and hit enter. This command lists the contents of the current directory, and should look something like this:

```
$ ls
Applications    Desktop         Downloads       Movies          Public

```

The 'ls' command simply lists the contents of a directory. To stick to the graphical user interface analogy, this is essentially your finder/explorer window, showing you the contents of the current folder. 

Unliike pwd, which doesn't accept any arguments and is always run as is, the 'ls' command can be run with various arguments and input that will change its behavior. In the simplest case as exemplified above, 'ls' will list the content of the current directory. You can also supply a path to the 'ls' command, to list the content of a different directory. So in the above example (if we're in /Users/axeljensen) providing the full path to the 'ls' command will give the same output as above, since we're already in that directory:

```
$ ls /Users/axeljensen
Applications    Desktop         Downloads       Movies          Public

```

So, in this example, ```ls``` is the command, and ```/Users/axeljensen``` is the input argument. In between those two, we can also provide various parameter arguments to change the output structure. These are preceded by a dash (-), and can be combined in various ways. For example, to list the directory content on separate lines, we can use the -1 parameter, and by combining it with the -l flag gives a bit more verbose output:

```
ls -1l /Users/axeljensen
```

This is what my output looks like:
```
$ ls -1l /Users/axeljensen
total 0
drwxr-xr-x  2 axeljensen  staff   64B Jun  1 12:00 Applications
drwxr-xr-x  2 axeljensen  staff   64B Jun  1 12:00 Desktop
drwxr-xr-x  2 axeljensen  staff   64B Jun  1 12:00 Downloads
drwxr-xr-x  2 axeljensen  staff   64B Jun  1 12:00 Movies
drwxr-xr-x  2 axeljensen  staff   64B Jun  1 12:00 Public
``` 

Now the actual content of the directories is listed one per line, with the name of the file/directory in the last column. The other columns show other more or less relevant information about the file/directory:

Column 1 `drwxr-xr-x` shows the file type and user permissions. The first character indicates the file type, where `d` indicates that this is a directory. Had it been a regular file, for example a text file  or so, we would've seen a `-` instead. The next 9 characters indicate the user permissions, which are split into three groups of three characters each. The first group indicates the permissions for the owner of the file/directory, the second group indicates the permissions for the group that owns the file/directory, and the last group indicates the permissions for everyone else. The characters can be `r` for read, `w` for write, and `x` for execute. If a permission is not granted, it will be indicated by a `-`. So in this case, the owner has read, write, and execute permissions, the group has read and execute permissions, and everyone else has read and execute permissions. If you're the owner of the file/directory, you can alter these permissions with the `chmod` command, but that's for later (more about file permissions and the chmod command: https://www.w3schools.com/bash/bash_permissions.php).

Column 2 `2` indicates the number of hard links to the file/directory, this is not something we'll go further into now (it's rarely something you'd care about).

The next two columns `axeljensen  staff` indicate the owner and group of the file/directory. In this case, the owner is `axeljensen` and the group is `staff`.

Column 5 `64B` indicates the size of the file/directory.

Column 6 `Jun  1 12:00` indicates the last modification date and time of the file/directory.

Column 7 `Applications` indicates the name of the file/directory, as we mentioned earlier.


Of course it will be difficult to remember all these commands and their various arguments in the beginning – the ones we use often will eventually stick though. Nevertheless, if we want to inspect the arguments that a command accepts, most commands have a manual page, that we can access by typing `man <command>`. So to see the manual page for the `ls` command, we can type `man ls`:


```
$ man ls

LS(1P)                                                                                                                                                                                            POSIX Programmer's Manual                                                                                                                                                                                           LS(1P)

PROLOG
       This manual page is part of the POSIX Programmer's Manual.  The Linux implementation of this interface may differ (consult the corresponding Linux manual page for details of Linux behavior), or the interface may not be implemented on Linux.

NAME
       ls — list directory contents

SYNOPSIS
       ls [−ikqrs] [−glno] [−A|−a] [−C|−m|−x|−1] \
           [−F|−p] [−H|−L] [−R|−d] [−S|−f|−t] [−c|−u] [file...]

DESCRIPTION
       For  each operand that names a file of a type other than directory or symbolic link to a directory, ls shall write the name of the file as well as any requested, associated information. For each operand that names a file of type directory, ls shall write the names of files contained within the directory as well as any requested, associated information. Filenames beginning with a <period> ('.')  and any
       associated information shall not be written out unless explicitly referenced, the −A or −a option is supplied, or an implementation-defined condition causes them to be written. If one or more of the −d, −F, or −l options are specified, and neither the −H nor the −L option is specified, for each operand that names a file of type symbolic link to a directory, ls shall write the name of the file  as  well
       as  any  requested, associated information. If none of the −d, −F, or −l options are specified, or the −H or −L options are specified, for each operand that names a file of type symbolic link to a directory, ls shall write the names of files contained within the directory as well as any requested, associated information. In each case where the names of files contained within a directory are written, if
       the directory contains any symbolic links then ls shall evaluate the file information and file type to be those of the symbolic link itself, unless the −L option is specified.

       If no operands are specified, ls shall behave as if a single operand of dot ('.')  had been specified. If more than one operand is specified, ls shall write non-directory operands first; it shall sort directory and non-directory operands separately according to the collating sequence in the current locale.

       The ls utility shall detect infinite loops; that is, entering a previously visited directory that is an ancestor of the last file encountered.  When it detects an infinite loop, ls shall write a diagnostic message to standard error and shall either recover its position in the hierarchy or terminate.

OPTIONS
       The ls utility shall conform to the Base Definitions volume of POSIX.1‐2008, Section 12.2, Utility Syntax Guidelines.

       The following options shall be supported:

       −A        Write out all directory entries, including those whose names begin with a <period> ('.')  but excluding the entries dot and dot-dot (if they exist).

       −C        Write multi-text-column output with entries sorted down the columns, according to the collating sequence. The number of text columns and the column separator characters are unspecified, but should be adapted to the nature of the output device. This option disables long format output.

       −F        Do not follow symbolic links named as operands unless the −H or −L options are specified. Write a <slash> ('/') immediately after each pathname that is a directory, an <asterisk> ('*') after each that is executable, a <vertical-line> ('|') after each that is a FIFO, and an at-sign ('@') after each that is a symbolic link. For other file types, other symbols may be written.

       −H        Evaluate the file information and file type for symbolic links specified on the command line to be those of the file referenced by the link, and not the link itself; however, ls shall write the name of the link itself and not the file referenced by the link.

       −L        Evaluate the file information and file type for all symbolic links (whether named on the command line or encountered in a file hierarchy) to be those of the file referenced by the link, and not the link itself; however, ls shall write the name of the link itself and not the file referenced by the link. When −L is used with −l, write the contents of symbolic links in the long format  (see  the
                 STDOUT section).

       −R        Recursively list subdirectories encountered. When a symbolic link to a directory is encountered, the directory shall not be recursively listed unless the −L option is specified.  The use of −R with −d or −f produces unspecified results.

       −S        Sort with the primary key being file size (in decreasing order) and the secondary key being filename in the collating sequence (in increasing order).

       −a        Write out all directory entries, including those whose names begin with a <period> ('.').

       −c        Use time of last modification of the file status information (see the Base Definitions volume of POSIX.1‐2008, <sys_stat.h>) instead of last modification of the file itself for sorting (−t) or writing (−l).

       −d        Do not follow symbolic links named as operands unless the −H or −L options are specified. Do not treat directories differently than other types of files. The use of −d with −R or −f produces unspecified results.
```
As you can see, this printed a huge amount of text to our terminal window (the thing I pasted above is just the first part, in your terminal you'll be able to scroll further down to see more arguments/options). At the top, there is some general information about the command, synopsis contains a description of how to run it (i.e. `ls <arguments> <input>`), and then under options you can see all the different arguments, often referred to as **flags**, that we can supply to this specific command and what they do. 

**To exit the manual page, hit 'q' on your keyboard.**

Alright, so now we've seen a few commands, and I'll show you a couple of more useful commands. To introduce a new important concept here, I'll write this in a bash block below, providing **comments** to explain what I'm doing. When you're writing bash code, anything that's preceeded by a hashtag '#' is interpreted as a comment, and will not be executed. It's pretty useless when typing commands interactively directly into the terminal, but when we move on to writing scripts (textfiles with whole chunks of serial commands), inserting comments to take notes of what you're doing is extremely important for your future self and others to understand what the original intention of the code was. So, let's see a few more commands, with comments explaining what they do:

```bash

# this is a comment, and will not be executed. If you copy paste this into the terminal and hit enter, you'll see that nothing is output.
# First, let's see what directory we're currently in, and what the contents of that directory are:
pwd
ls -1l

# This gives us a clear idea about where we are and what files/directories are in the current directory. Now we'll create a new directory, using the mkdir (make directory) command:
mkdir test_directory

# let's do ls again, just to confirm that the directory was created:
ls -1l

# if we'd have forgotten that we've already created this directory and run the same command again:
mkdir test_directory 
# you will see an error message printed to the terminal:
# mkdir: cannot create directory ‘test_directory’: File exists
# by default, mkdir will throw an error of the directory already exists. In this case, this is completely harmless, but would this have been part of a longer script, the whole script would have stopped executing at this point. So a good habit to get into is to use mkdir in combination with the -p flag, telling the command to create the directory if it doesn't exist, and do nothing if it does exist. So let's try that:
mkdir -p test_directory

# great, no error message this time. Now let's move into the directory we just created, using the cd (change directory) command:
cd test_directory

# let's check that we're in the right directory:
pwd
# should show something like
# /Users/axeljensen/test_directory

# let's create a new, empty file in this directory using the touch command:
touch test_file.txt

# let's list the contents of the directory to confirm that the file was created:
ls -1l

# to quickly explore the content of a file, we can use the head command:
head test_file.txt
# this will show the first 10 lines of the file. Since we just created an empty file, nothing will be printed to the terminal. So let's add some content to the file using the echo command, together with the output redirection operator.
# echo just prints whatever you give as input to a terminal:
# type:
echo "Hello world!"
# and you'see Hello world! printed to the terminal. To tell the terminal to store the output of a command into a text file, we can use the output redirection operator (>) or (>>). The difference between the two is that the first one will overwrite the content of the file if it already exists, while the second one will append to the file. In this case it doesn't really matter since the file is empty, but a good thing to know is that bash is ruthless when it comes to overwriting files, it will not ask twice! 

# anyway, for now we'll use the single greater than sign and just overwrite the file with the new content:
echo "Hello world!" > test_file.txt

# notice that nothing was printed to the terminal this time, which is completely normal since we redirected the output into a text file.

# try the head command again to see the content of the file:
head test_file.txt

# and you should see the expected output of the command, Hello world!, in our previously empty file.

# now let's try to append something to the file, using the double greater than sign:
echo "Ola mundo!" >> test_file.txt

# let's check the content of the file again:
head test_file.txt

# and you should see both lines printed to the terminal, as expected.

# a good thing to know is that we can use '.' as a shortcut for the current directory, and '..' as a shortcut for the parent directory (i.e., one step up). So, if we want to move back to the parent directory, we can use the cd command with '..' as an argument:
cd ..

# let's check that we're back in the parent directory:
pwd

# and another useful shortcut is the '-' argument to the cd command, which will take you back to the previous directory you were in. So if we want to go back into the test_directory, we can use:
cd -

# now we're back in the test_directory, and we can check that with pwd again:
pwd


# let's make a copy of the test_file.txt file, using the cp (copy) command:
cp test_file.txt test_file_copy.txt

# and if we would like to edit this file manully (i.e., by typing with the keyboard), we can use a command line text editor. Many different ones are available, but we'll use nano, which is available with most linux distributions.

# open the copied file with nano:
nano test_file_copy.txt


# it's not the most user friendly interface, but now you should see the content of the file "full screen" in the terminal. You can use the arrow keys to move around, and type your keyboard to make edits. 

# to exit nano, type 
Ctrl + X, and if you have made any changes, it will ask if you want to save them. Press Y to save, or N to discard changes.

```

---

Next: [Writing Scripts](Writing-Scripts)
