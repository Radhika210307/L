# L

1. Execute various LINUX commands for:
i. Information Maintenance
1. wc (Word Count)
Purpose: Counts lines, words, and characters in files.
-l: Count lines only
-w: Count words only
-c: Count bytes/characters only
Example: wc abc.txt displays lines, words, and characters in abc.txt.
wc (word count)
![Uploading 17647393898747821801340889105632.png…]()


3. clear
Purpose: Clears the terminal screen.
Usage: Type clear and press Enter.
Shortcut: Ctrl + L (works in most terminals).
4. cal (Calendar)
Purpose: Displays a calendar.
cal: Shows current month
cal YEAR: Shows calendar for entire year
cal MONTH YEAR: Shows specific month of a year
Example: cal 2023 shows calendar for year 2023.
wc (word count) screenshot wc (word count) screenshot
5. who
Purpose: Shows who is logged into the system.
Displays username, terminal, login date/time and remote host (if applicable). Useful for monitoring user sessions.
wc (word count) screenshot
6. date
Purpose: Displays or sets system date and time.
date +%Y: Current year
date +%m: Current month
date +%d: Current day
Example: date "+%Y-%m-%d" shows date as YYYY-MM-DD.
wc (word count) screenshot
7. pwd (Print Working Directory)
Purpose: Shows current working directory's full path.
Usage: Type pwd.
Helpful for navigation, script writing, and verifying current location.
wc (word count) screenshot
ii. File Management
1. cat
Purpose: Concatenates and displays file contents.
Usage: cat file1 file2 → displays contents of both files.
Options:
-n: Show line numbers.
-b: Number non-blank lines only.
Example: cat notes.txt
cat command screenshot
2. cp
Purpose: Copies files or directories.
Usage: cp source.txt destination.txt
Options:
-r: Copy directories recursively.
-i: Prompt before overwrite.
cp command screenshot
3. rm
Purpose: Removes (deletes) files or directories.
Usage: rm filename
Options:
-r: Remove directories recursively.
-i: Confirm before deleting.
⚠️ Be cautious — deletion is permanent.
rm command screenshot
4. mv
Purpose: Moves or renames files and directories.
Usage: mv oldname.txt newname.txt
Example: mv docs/ backup/ → moves files to backup.
mv command screenshot
5. cmp
Purpose: Compares two files byte by byte.
Usage: cmp file1 file2
Output: Prints the first difference found.
cmp command screenshot
6. comm
Purpose: Compares two sorted files line by line.
Usage: comm file1 file2
Output: Displays lines unique to each file and common lines.
comm command screenshot
7. diff
Purpose: Displays line differences between two files.
Usage: diff old.txt new.txt
Common for version comparison and patch creation.
diff command screenshot
8. find
Purpose: Searches for files and directories.
Usage: find /home -name "*.txt"
Options:
-type f: Find files only.
-mtime -1: Modified within last 24 hours.
find command screenshot find command screenshot
9. grep
Purpose: Searches for text patterns within files using regular expressions.
Usage: grep "pattern" filename
Options:
-i: Ignore case.
-n: Show line numbers.
-r: Search recursively.
grep command screenshot
10. awk
Purpose: Pattern scanning and processing language for text files.
Usage: awk '{print $1}' data.txt
Example: Extracts and prints the first column from data.txt.
awk command screenshot
iii. Directory Management
1. cd (Change Directory)
Purpose: Used to switch between directories in the file system.
cd [directory]: Move into the specified directory.
cd ..: Move up one directory level.
cd ~: Navigate to the home directory.
cd -: Go back to the previous directory.
Example: cd Documents — changes the current location to the Documents folder.
cd command example
2. mkdir (Make Directory)
Purpose: Creates new directories.
mkdir [name]: Creates a single directory.
mkdir -p path/to/dir: Creates nested directories if they don’t exist.
Example: mkdir Projects — creates a new folder named “Projects”.
mkdir command example
3. rmdir (Remove Directory)
Purpose: Deletes an empty directory.
rmdir [name]: Removes the specified empty directory.
rm -r [name]: Deletes a directory and all its contents (⚠ use carefully).
Example: rmdir test — removes the “test” folder if it’s empty.
rmdir command example
4. ls (List Directory Contents)
Purpose: Displays files and directories within the current working directory.
ls: Lists basic file names.
ls -l: Displays detailed information (permissions, owner, size).
ls -a: Shows hidden files as well.
ls -lh: Displays sizes in a human-readable format.
Example: ls -alh — lists all files (including hidden ones) with details.
ls command example
2. Execute various LINUX commands for:
i. Process Control
1. fork
Purpose: Creates a new process by duplicating the existing process.
The original process is called the parent and the newly created one is the child.
fork() splits the execution into two concurrent processes.
Returns 0 to the child process.
Returns the child’s process ID (PID) to the parent process.
Returns -1 if process creation fails.
Example:

pid = fork()
if pid == 0:
    print("Child process")
else:
    print("Parent process")
Result: Both processes run independently, often used for parallel execution or multitasking.
fork example output fork example output
2. getpid (Get Process ID)
Purpose: Retrieves the Process ID (PID) of the running process.
Useful for identifying or controlling a specific process.
getpid() returns the unique ID of the current process.
Often used along with fork() to differentiate parent and child.
Example:
echo $$
This prints the PID of the current shell.
getpid example output
3. ps (Process Status)
Purpose: Displays information about active processes.
Helps monitor what programs are running and their resource usage.
ps: Lists current shell processes.
ps -e: Displays all system processes.
ps -f: Shows detailed info like PID, PPID, and command path.
Example:
ps -ef
This lists every running process with full details.
ps command output
4. kill
Purpose: Sends a signal to terminate or control a process.
Typically used to stop unresponsive or background processes.
kill PID: Terminates the process with given PID.
kill -9 PID: Forces termination immediately (SIGKILL).
kill -l: Lists all available signals.
Example:
kill -9 1024
This immediately stops the process with PID 1024.
kill command output
5. sleep
Purpose: Pauses program execution for a specific amount of time.
Commonly used in scripts to introduce delays or control timing between commands.
sleep N: Suspends execution for N seconds.
sleep 2m: Pauses for 2 minutes.
sleep 0.5: Works with fractional seconds too.
Example:
echo "Starting..."; sleep 3; echo "Done!"
Output appears after a 3-second pause.
sleep command example
ii. Communication
1. Input-Output Redirection
Purpose: Redirects the flow of input and output between files and commands, allowing flexible data handling without manual copying.
<: Redirects input — takes data from a file instead of the keyboard.
>: Redirects output — sends output to a file (overwrites existing content).
>>: Appends output — adds new data to the end of an existing file.
2>: Redirects errors — stores error messages in a file.
Example: cat < input.txt > output.txt reads data from input.txt and writes it to output.txt.
Use Case: Helps automate workflows, save logs, and chain commands efficiently.
Input-Output Redirection example
2. Pipe ( | )
Purpose: Connects the output of one command directly to the input of another, creating a continuous data flow — known as a pipeline.
Symbol: |
Each command processes data sequentially, one feeding into the next.
Reduces temporary file creation and improves efficiency.
Example: ls -l | grep ".py" | wc -l
This lists files, filters only Python files, and counts how many exist.
Use Case: Piping is vital in shell scripting and automation for building command chains that analyze, filter, and transform data seamlessly.
Pipe example
iii. Protection Management
1. chmod (Change File Mode)
Purpose: Used to change file or directory permissions (read, write, execute) for the owner, group, and others.
Permissions are represented either **symbolically (r, w, x)** or **numerically (0–7)**.
r → Read permission (4)
w → Write permission (2)
x → Execute permission (1)
Numeric mode: Sum of bits for each category — chmod 755 file.txt gives full access to owner, and read+execute for others.
Symbolic mode: chmod u+x file.sh adds execute permission for the user.
Use Case: Controls access to sensitive files and executable scripts.
chmod example
2. chown (Change Owner)
Purpose: Changes the ownership of a file or directory to a different user or group.
chown newuser file.txt → Assigns ownership of file.txt to newuser.
chown newuser:newgroup file.txt → Changes both user and group ownership.
Requires administrative privileges (root access).
Use Case: Essential in multi-user systems for managing file access control and maintaining security boundaries.
chown example
3. chgrp (Change Group)
Purpose: Changes the group ownership of a file or directory without modifying the file’s owner.
chgrp developers file.txt → Assigns developers group ownership to file.txt.
Often used with chown for complete ownership adjustments.
Use Case: Ensures proper access control among team members sharing common resources within the same group.
chgrp example
