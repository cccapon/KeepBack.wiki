xx
About
KeepBack is a small backup application. It is used to archive files and directories to USB hard drives or to
Network Attached Storage (NAS) drives.
KeepBack is intended for the home user and has these features:
• Keeps historical copies
Copies of all of your documents are maintained going back in time. If disaster strikes and your current file
becomes corrupt, an older copy may save the day.
• Reverse incremental backups
With KeepBack, the most recent backup is a complete replica of all your current files. Older backups only
have copies of files that changed from one backup to the next.
• Can be safely interrupted
While underway, backups can be stopped at any time without concern and restarted at a later date. Files
already preserved, stay preserved. Only outstanding changed files will be backed up when KeepBack is
launched again.
• Automatic maintenance of backup sets
KeepBack has a system in place to merge older backups to conserve disk space. This is done over time
based on a schedule you set.
• Portable across platforms
Written in C#, KeepBack can be run on any system which supports the .NET platform. This includes
systems which support the Mono run-time environment. KeepBack has been tested on Windows XP,
Vista, Windows 7 and Debian GNU/Linux.
3KeepBack – a small backup solution
Getting Started
The first step is to download and installing the software.
Before launching a backup, you need to tell KeepBack what to preserve and where to store backups.
KeepBack uses configuration files to hold this information and they can be stored anywhere on your system.
Backups can be launched on a regular basis, either once a week, once a day or even several times an hour,
depending on your needs.
Installing the software
Download
The software is available for download on the SourceForge project site. There is an archive for the source
and a single download for the executable.
http://sourceforge.net/projects/keepback/files/
Select the latest version and download it.
Installation
KeepBack is a single executable and does not need to be installed to a particular location. All settings are
maintained in a configuration file with a .keep extension so KeepBack can also be run as a portable
application.
There is no installer, so locate the KeepBack.exe file in a convenient place and run it from there.
Runtime Environment
In addition to the executable, KeepBack requires the Microsoft .NET platform v2.0 or greater for the run-
time environment. On non-Windows platforms, a current release of the Mono .NET environment will be
sufficient.
With the Mono environment, start the application using the run-time launcher:
mono KeepBack.exe
Command Line Options
There is one command line option – the path to a configuration file. If provided, KeepBack will start with
that configuration file selected, otherwise, one can be chosen from the interface.
Eg:
KeepBack.exe D:\Backup\MyConfig.keep
mono KeepBack.exe /home/user/myconf.keep
4KeepBack – a small backup solution
Configuration file
Purpose
A configuration file is a container of information that tells KeepBack which files you would like to preserve
and where you would like to store the backup archive.
You can have any number of configuration files, but usually there will be one per computer. The files have a
file name extension of .keep and can be stored anywhere accessible.
Creating a new file
When preparing for a backup, a configuration file must be created to hold the configuration information. For
your first backup, this file must be created and stored in an accessible location.
The first step after starting KeepBack is to select File / New from the menu:
5KeepBack – a small backup solution
The file select window will open. Locate the folder and provide a name for where you want the con