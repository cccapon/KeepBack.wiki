# KeepBack - a small backup solution

Author: Chris Capon

2015-12-31

Licensed under GNU General Public License version 3.0

<https://github.com/cccapon/KeepBack/>


------------------------------------------------

| __Table of Contents__                                                 |
| --------------------------------------------------------------------- |
| [About](#about)                                                       |
| [What's New](#whats-new)                                              |
| [Upgrading from Previous Versions](#upgrading-from-previous-versions) |
| [Getting Started](#getting-started)                                   |
| [Installing the Software](#installing-the-software)                   |
| [Archives](#archives)                                                 |
| [Operation](#operation)                                               |
| [Support](#support)                                                   |

-------------------------------------------

# About

__KeepBack__ is a small backup application. It is used to archive files and directories
to __USB__ flash drives or to __Network Attached Storage (NAS)__ drives.

![Main Window](./images/Main-Window.png)

__KeepBack__ is intended for the home user and has these
features:

- __Keeps historical copies__

	Copies of all of your documents are maintained going back in time. If disaster strikes
and your current file becomes corrupt, an older copy may save the day.

- __Reverse incremental backups__

	With KeepBack, the most recent backup is a complete replica of all your current files.
Older backups only have copies of files that changed from one backup to the next.

- __Can be safely interrupted__

	While underway, backups can be stopped at any time without concern and restarted at a
later time. Files already preserved, stay preserved. Only outstanding changed files will
be backed up when KeepBack is launched again.

- __Automatic maintenance of backup sets__

	KeepBack has a system in place to merge older backups to conserve disk space. This is
done over time based on a schedule you set.

- __Portable across platforms__

	Written in __C#__, __KeepBack__ can be run on any system which supports the __.NET__
platform. This includes systems which support the [__Mono__](http://www.mono-project.com/) run-time environment.
__KeepBack__ has been tested on __Windows XP__, __Vista__, __Windows 7__, __Windows 10__
and __Debian GNU/Linux__.  There is a good chance it will run under __OS/X__ if the
__Mono__ platform is installed.


----------------------------------------

# What's New

With the __2.0__ release, a number of changes have taken place.  Here is a brief overview:

- Configuration files can now hold information on only one archive.
- Configuration files are now always saved in the Archive folder.
- New main screen interface.
- Multi-threaded.
- Built in Log file viewer.

------------------------------------------

# Upgrading from previous versions

If you previously were running the __1.0__ version of __KeepBack__, your current archive
configuration files will be automatically upgraded to version __2.0__ when the file is
loaded and the _Editor_ invoked.  From within the _Editor_, make sure the upgraded
configuration properly reflects your backup needs.

With __2.0__, the archive configuration no longer supports
multiple archives in one file, so if your __.keep__ file has more than one archive, you will
have the opportunity to select them one at a time for upgrade.

Also with __2.0__ the __.keep__ configuration file is now stored in the archive folder
along with the backup files.  Once the archive configuration has been upgraded in the
_Editor_, you will be asked to store it in the archive folder.

------------------------------------------

# Getting Started

The first step is to download and install the software.

Before launching a backup, you need to tell __KeepBack__ what you want preserved and
where you want to store your backups. This is done by creating a new backup archive and
configuring it.

Backups can be launched on a regular basis, either once a week, once a
day or even several times an hour, depending on your needs.

--------------------------------------------

# Installing the software

## Download

The software is available for
[download](https://github.com/cccapon/KeepBack/releases/)
on the __GitHub__ project site in the _releases_ section.
Select the latest version and download it.

- https://github.com/cccapon/KeepBack/releases


## Installation

__KeepBack__ is a single executable and does not need to
be installed to a particular location. All settings are maintained in a
configuration file stored with the backup archive.  This means __KeepBack__ can also
be run as a [portable application](https://en.wikipedia.org/wiki/Portable_application).

There is no installer, so locate the __KeepBack.exe__ file in a convenient place and
run it from there.

## Runtime Environment

In addition to the executable, __KeepBack__ requires the __Microsoft .NET__
platform __v4.0__ or greater for the run-time environment. On non-__Windows__ platforms,
a current release of the [__Mono.NET__](http://www.mono-project.com/) environment
will be sufficient.

With the __Mono__ environment, start the application using the run-time launcher:

- __mono KeepBack.exe__

## Command Line Options

There is one command line option – the path to a configuration file. If provided,
__KeepBack__ will start with that configuration file selected, otherwise, one can
be chosen from the interface menu.

Eg:

- __KeepBack.exe D:\\Backup\\MyConfig.keep__
- __mono KeepBack.exe /hd/backup/myarchive/myarchive.keep__


--------------------------------------------------

# Archives

## Purpose
 
An archive is simply a directory (usually located on a __USB__ flash drive or local __NAS__ hard
drive) where the backup files are stored. You can have any number of archives,
but usually there will only be one per computer.

Within the archive folder, a configuration file exists which stores the settings for the
backup.  It specifies which directories to back up and what files to include
or ignore. The configuration file has a file name extension of __.keep__ and is always
stored in the archive folder.

## Creating a New Archive

When preparing to do your first backup, an archive configuration file must be created
to hold your settings. This file must stored in an empty folder on your backup drive.
This folder will also be the archive directory which contains all the backup files
along with their history.

The first step after starting __KeepBack__ is to select __File / New__ from the menu:

![File New](./images/File-New.png)

The file select window will open.

Locate an empty folder or create a new one, then provide a name for the configuration file.
By default it will be called "__Archive.keep__" and the directory you save it to will become
the new archive.  This is where all your backup files will be stored.

![File New Save](./images/File-New-Save.png)

Once you click the __Save__ button, an empty configuration file is created and __KeepBack__
returns to the main screen ready for the next step.

## Editing the Archive Configuration

To modify the configuration file, start at the main __KeepBack__ screen. The name of
your configuration file will appear at the top on the application’s title bar.
If no file name is shown, select __File / Open__ from the menu and select the __.keep__ 
file from your archive folder.

When ready, select __File / Edit__ from the menu and a new screen will appear where
you can modify the settings.

![Tools Edit](./images/Tools-Edit.png)

The next panel that opens can be used to define the properties of the
Archive.

![Edit Archive](./images/Edit-Archive.png)

### Location

The location of the archive is determined by the folder where the __.keep__ file is
stored.  This path is shown at the top of the form.

### Merging dated backups

When backups are performed, each one will be stored in a folder named
after the current date and located inside the Archive directory. The
most recent dated folder contains all of your current files, while older
ones contain just files which have changed over time.

Backups can take a lot of disk space and it generally isn’t necessary to
keep all possible copies of all files for all time. Instead, a copy is
made only if a file has changed since the last backup.

One way that __KeepBack__ manages disk space is by merging older
backups and eliminating duplicate files. Merging provides a reasonable
balance between optimizing disk space and having good recovery choices
for files that change. Each time a backup is performed, __KeepBack__ first
checks the older dated folders to see which can be merged.

Merging is done based on the Archive settings on this panel. In general,
the default settings will be sufficient, but you can adjust them to suit
your needs.

 Period  | Default | Explanation
 ------- |:-------:| ----------------------------------------------------------
 Seconds |    60   | After 60 seconds, backups will be merged in to a minute backup.
 Minutes |    60   | After 60 minutes, minute backups will be merged in to an hourly backup.
 Hours   |    24   | After 24 hours, hourly backups will be merged in to a single daily backup.
 Days    |    15   | After 15 days, daily backups will be merged in to a single monthly backup.
 Months  |     6   | After 6 months, monthly backups will be merged in to a single yearly backup.
 Years   |    99   | Yearly backups are kept indefinitely.


Backups can be run as often as you like. Many backups done over the
course of an hour will eventually be merged in to a single hourly backup
to conserve space. Many hourly backups will eventually be merged in to a
daily backup. Daily backups are merged in to monthly backups. Monthlies
are merged in to yearly backups and yearly backups are preserved
indefinitely.

If you are unsure what to change, leave the above fields at their
default settings for now.

### Managing Log Files

Every time a backup is performed, a log file is created which keeps track of any changes
__KeepBack__ makes to the archive.  These log files will build up over time.  A setting for
the number of days over which to keep log files can be adjusted.  By default, log files
will be kept for 90 days.  Setting this value to zero disables the automatic cleanup
of log files.

## Adding a Backup Folder

Each time you run a backup, there will be various folders on your hard drive you would
like to preserve.  At this point, you can start to identify those folders by adding them
to the archive.

### Selecting a Directory 

In general, you don't need to back up all the files on your computer as many of them
can be recovered by simply reinstalling software. Instead, select the
files and folders with your critical data – like your documents and
photographs. Some good candidates would be:

  Operating System | Folder
  ---------------- | --------------------------------
  Windows 7,8,10   | C:\\Users                  
  Windows XP       | C:\\Documents and Settings 
  Linux            | /home                      


From the Archive panel, click the green plus sign __(+)__ on the right
side to add a new Folder.

![Edit Archive Add Folder](./images/Edit-Archive-Add-Folder.png)

### Folder Properties

The Folder panel allows you to specify more details about how a directory will
be backed up. The __Name__ field at the top will be the name of the folder
in the Archive where the backup files are stored. An example might be
if you want __C:\\Users__ backed up, a good Archive name for it would
be __Users__.
 
On the right side, select the yellow folder icon to pick a path on your computer
to be backed up. In the example above, you would select the __C:\\Users__ folder.

![Edit Folder](./images/Edit-Folder.png)
 
Once a folder is selected the __Path__ field will be updated with the directory path.
The name will also appear in the left hand navigation panel under the Archive.

### Defining Filters

For each backup folder, a series of filters can be defined which limit
the files and directories to be preserved in the archive. There are three
types of filters available:

 Type        | Explanation
 ----------- | -----------------------------------------------------
 Exclude     | Identifies files and folders which will not be included in the archive. This is the most common type of filter to apply. Use it to eliminate files you don’t need, like internet browser caches or temporary file folders.
 Include     | Commonly used after an __Exclude__ filter to allow some files to be added back in to the backup. Generally, you won’t use this type of filter except under special circumstances where a previous filter with a broad scope has excluded some files you want to keep.
 Backup Once | Used to specify files and folders to be included in the backup but which do not need historical copies made when they change.  Use this filter if you have a large file to back up but don't want to keep old versions of when it changes.  A good candidate for this might be your mail folders.

You can add as many filters as you like and they will each be applied in turn, one after
the other.  If, at the end, a file is still included, it will be backed up.

Example: to add a new __Exclude__ filter, click on the green plus sign __(+)__ next to the
filter list box.

![Edit Folder Add Filter](./images/Edit-Folder-Add-Filter.png)

The Filter panel will appear.

### Filter Patterns

The Pattern field at the top is used to match files or folders. Anything
that matches will either be included, backed up once or excluded
depending on the filter type being defined.

![Edit Filter](./images/Edit-Filter.png)

Filters use special characters to match multiple files, folders or
combinations of both.

- Patterns can be simple, like the name of a file:
	- example:  __MyDocument.txt__


- The star (__\*__) character matches multiple characters:
	- example:  __Fred\*.txt__
	- matches:  __FredFlintstone.txt__  and  __Fred123.txt__


- The question mark (__?__) character matches a single character:
	- example:  __Fred?.txt__
	- matches:  __FredX.txt__  and  __Fred2.txt__


- Patterns can include directory separators (__/__) or (__\\__) along with multiple levels of directories:
	- example:  __Documents/Temp/\*.bak__
 
 
- Patterns that start with a directory separator only match starting from the top level folder (absolute path):
	- example:  __/Documents/Accounting/\*.doc__


- Patterns that do not start with a directory separator will match anywhere they are found in the folder hierarchy (relative path):
	- example:  __Cache/\*__
	- matches:  __/Documents/Cache/\*__  and __/Browser/Temporary/Cache/\*__


- Patterns that end with a directory separator only match directories
(not files):
	- example:  __Cache/Temp/__


- Patterns that do not end with a directory separator only match files
(not directories):
	- example:  __\*.bak__


- A special pattern for matching any number of sub-directory levels is
three periods (...) between directory separator characters:
	- example:  __Cache/.../\*.bak__
	- matches:  __/Temporary/Cache/Hidden/Folder/Files/system.bak__


### Radio Buttons

The radio buttons on this panel help with the last four rules above.
They are used to set or remove the leading and trailing directory
characters (__/__) and (__\\__) and also identify how the filter
will be applied.


### Completion

When finished, use the blue return arrow in the top right corner to
return to the Folder panel. The left side navigation panel can also be
used to move about by clicking on any level.

![Edit Filter Return](./images/Edit-Filter-Return.png)


## Saving changes

### Folder

At the Folder panel, you can add more __Include__, __Exclude__ or __Backup Once__
filters using the green plus __(+)__ button as necessary.

If you need to remove a filter, first select it by clicking on it in the
filter list, then click the red X __(x)__ button next to the list.

When finished setting filters, use the blue return icon in the top right
corner to return to the Archive panel.

![Edit Folder Return](./images/Edit-Folder-Return.png)


### Archive

At the Archive panel, you can add more folders using the green
plus __(+)__ button as necessary to ensure all your computer's
significant data will be preserved.

If you need to remove a folder, first select it by clicking on it
in the folder list, then click the red X __(x)__ button next to
the list.

The last step is to save the Archive configuration file changes out
to disk.  Simply closing the window will prompt you to save any changes,
but from this panel the __Save__ button can also be clicked to save
changes without leaving the maintenance screen.

![Edit Archive Save](./images/Edit-Archive-Save.png)
 
When ready, close the panel to return to the
main __KeepBack__ screen.

--------------------------------------------------------

# Operation

## Frequency

Periodically (every day, week or month) you should launch a backup. It
is up to you to decide how often you will run a backup. Usually the
decision is a balance between convenience and risk. The longer you go
without a backup, the more data you stand to lose if your hard drive
fails.

Generally speaking, you shouldn’t go more than a week without launching
a backup.

## Starting KeepBack

Under most circumstances, you can simply launch __KeepBack.exe__ and run
your backup.  However, if your archive needs to back up files which your
user account does not have permission to access, you will need to launch
it from an account that does.

Under __Microsoft Windows__, this involves running __KeepBack__ with administrative priviledges.  From __Windows Explorer__, __right-click__
on __KeepBack.exe__ and select "__Run as administrator__".

## Selecting a Control File
 
After starting __KeepBack.exe__, open the archive configuration file you
created for the backup. Select __File / Open__ from the menu, browse
to your archive folder, then locate the __.keep__ file.

![File Open](./images/File-Open.png)

For convenience, it is also possible to start  __KeepBack__ from a
shortcut with an additional command line parameter which is the name of
the configuration file you want to use.

## Launching the Backup
 
When you are ready, click the __Begin Backup__ button to start the process.

![Begin Backup](./images/Begin-Backup.png)

Your first backup will take a _long_ time to run. A copy of every file
must be made to the backup media. Subsequent backups will be much faster
because only files that changed will be copied. For your first backup,
please be patient and allow lots of time.

During the backup, __KeepBack__ looks for files which have been
added, changed, or deleted, then copies those files to the backup media.

A new dated folder will be created in the archive for this backup and it
will contain the most recent copy of every file you want preserved.
Earlier dated folders in the archive will contain only copies of files
which have changed over time.

## Pausing, Cancelling and Restarting

The backup process can safely be interrupted
at any time by clicking either the __Pause__ or __Cancel__ button.
__KeepBack__ will finish the file it is working on, then stop.

The __Pause__ button allows you to temporarily stop the backup process then
resume again.  The __Cancel__ button permanently halts the backup process.
Either button can safely be used at any time. After pausing the backup,
just click the __Resume__ button to continue the backup process.

![Pause Cancel](./images/Pause-Cancel.png)


## Finalizing
 
With your backup complete, the job is done.  __KeepBack__ can be shut down
until it is time for the next backup. Take the time to look over your
archive folder and get familiar with the file layout. It is always a
good idea to verify that the backup worked and the files you need are
preserved.

## Log Files

A log file for each backup is kept in the archive folder. You can review
it for any error messages and to see which files have changed since your
last backup. If any files were skipped during the back process, the log
file is where you will find further information on why they were
skipped. Usually it will be for the reason that __KeepBack__ does not
have permission to access the file or it is in use by some other
application.

To view the log file from within __KeepBack__, select
__Tools / Logs__ from the menu.  A new window opens from which you
can select any of the historical logs for your archive.  Select one
of the dates and a log file browser window will open with the details.

When finished reviewing the log, use the blue return arrow in the top
right corner to return to the Log Browser panel.

![Log Viewer](./images/Log-Viewer.png)

## Turn off your drive

When using a __USB__ hard drive as your backup media, it is a good idea
to protect your backup by turning the drive off when not in use. __USB__
drives should be safely unmounted using your operating system’s controls,
then shut down. By leaving the drive off or disconnected when not in use,
your archive will be protected from accidental corruption should a
disaster hit your computer.

# Support

__KeepBack__ has a __GitHub__ [page](https://github.com/cccapon/KeepBack/)
with further details and information.

<https://github.com/cccapon/KeepBack/>

If you have a question or would like to request a feature, please feel
free to open a new Issue in the Issues tab.
