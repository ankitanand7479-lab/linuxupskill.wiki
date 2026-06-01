#Which command will display your current working directory?
```
 pwd
```
#List all files and directories, including hidden ones, in your current directory in a
detailed format.
```
ls -al
```
#Create a directory named project_files inside your Home directory.
```
mkdir /home/username/project_files 
```
we use mkdir command to make a directory

#Change your current working directory to /etc and verify it.
```
cd /etc for changing working directory to etc
pwd for verify
```
#Create three empty files named report1.txt, report2.txt, and report3.txt in the
project_files directory.
```
cd /home/amitesh/project_files
touch report1.txt report2.txt report3.txt
```
#Use the cat command to create a new file named notes.txt and add some text content to it.
```
cat > notes.txt (using this command we can write text)
```
#Display the calendar for the year 2026.
```
cal 2026
```
#Display the calendar for the month of October 2025.
```
cal 10 2026
```
#Show the current date and time in your terminal.
```
date
```
#Find out the username of the currently logged-in user.
```
whoami
```
#Create a nested directory structure home location/training/linux/commands in a
single command.
```
mkdir -p /home/ankit/location/training/linux/commands
```
#Create a file calendar inside commands location, which should contain calendar of
2030.
```
cal 2030 > /home/ankit/location/training/linux/commands/calendar
```
#List all files in the /tmp directory that start with the letter “s”.
```
ls -a /tmp/s*
```
#Display files in reverse order sorted by modification time.
```
ls -rtl
```
#Display the content of calendar file on the screen.
```
cat /home/amitesh/location/training/linux/commands/calendar
```
