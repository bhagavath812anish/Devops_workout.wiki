Sudo 

 cd /etc/sudoers.d/
 create a file 
  '#echo "student ALL=(ALL) ALL" > /etc/sudoers.d/student"
 chmod 440 /etc/sudoers.d/student

Rebooting and Shutting Down

 halt the system  
     * shutdown -h
 reboot issues 
     * shutdown -r 

When administering a multiuser system, you have the option of notifying all users prior to shutdown as in:

* $ sudo shutdown -h 10:00 "Shutting down for scheduled maintenance."

Locating Applications
* which diff
* whichis diff


Accessing Directories

echo $HOME

Absolute pathname method: $ cd /usr/bin
Relative pathname method:   $ cd ../../usr/bin

cd /	Changes your current directory to the root (/) directory (or path you supply)
ls	List the contents of the present working directory
ls –a	List all files including hidden files and directories (those whose name start with . )
tree	Displays a tree view of the filesystem

Hard and Soft (Symbolic) Links

ln file1 file2

Note that two files now appear to exist. However, a closer inspection of the file listing shows that this is not quite true.

Navigating the Directory History
pushd

popd

Viewing Files

cat	Used for viewing files that are not very long; it does not provide any scroll-back.
tac	Used to look at a file backwards, starting with the last line.
less	Used to view larger files because it is a paging program; it pauses at each screenful of
         text, provides scroll-back capabilities, and lets you search and navigate within the file.
         Note: Use / to search for a pattern in the forward direction and ? for a pattern
          in the backward    direction.
tail	Used to print the last 10 lines of a file by default. You can change the number of lines by 
        doing -n 15  or just -15 if you wanted to look at the last 15 lines instead of the default.
head	The opposite of tail; by default it prints the first 10 lines of a file.

To set the time stamp to a specific time:
$ touch -t 03201600 myfile

This sets the file, myfile's, time stamp to 4 p.m., March 20th (03 20 1600).


Removing a File

mv	Rename a file 
rm	Remove a file 
rm –f	Forcefully remove a file
rm –i	Interactively remove a file
mv	Rename a directory
rmdir	Remove an empty directory
rm -rf	Forcefully remove a directory recursively


I/O Redirection

do_something < input-file

If you want to send the output to a file, use the greater-than sign (>) as in:
$ do_something > output-file


Wildcards and Matching File Names

You can search for a filename containing specific characters using wildcards.

Wildcard	Result
? 	Matches any single character
*	Matches any string of characters
[set]	Matches any character in the set of characters, for example [adf] will match any occurrence of "a", "d", or "f"
[!set]	Matches any character not in the set of characters