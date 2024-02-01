## The Astro Student Computing Lab

Data analysis sessions and tutorials will take place in the Astro Computing Lab in ESS.  
You will receive an envelope with your username and password to these computers at the beginning of the course.  
The machines should have all needed astronomy software installed (except python software that can be installed with pip).
In addition, ``kirk`` is the central server.  Note that this machine is not physically accessible. 
You can also choose to use your own laptop to connect to the machines in the Astro Computing Lab instead (see instructions below).  
There are enough computers so that every group can use one, but not enough for all students, so please bring your laptop if you have one.

The computers in the Astro Computing Lab all run Linux, with which you should be familiar from PHY 277.  
If you are a bit rusty on your Linux command line skills, you may find a "cheat sheet" such as [this one](https://image.isu.pub/090512182655-0429aa8f37f546af9770298480657ef3/jpg/page_1.jpg) useful.

A general description of the computing machines and software available can be found [here](https://www.astro.sunysb.edu/astro/localcomputing.html).


#### Your log-in

You will receive either an e-mail, or a sheet of paper with your username and initial password.  **Do not give this paper to anybody else, or leave it lying around.**  
With this account, you can log into any computer in the computing lab, directly or remotely (remote access is describe below). 
Your first action should be to change your password (see below).  

#### When using the astro lab computers in person

The fastest (and recommended) desktop manager on our systems is ``MATE``.  
To select it, click on the settings wheel on the screen where you enter your password.
**Please make sure to log out when you are done!**  Do not just leave the computer with the screen locked.  
**Do not restart the computer!**  

#### Set-up, home and data directories

The first time that you log into a specific machine in the lab (e.g. ``spock``), it will set up basic configuration files in your account's home directory on that machine, ``/home/<username>``.  
This will make subsequent log-ins to the same machine faster.  **Everything else in /home/username will be deleted every night.**  
To not lose your files, keep them on ``/kirk/home/<username>`` or ``/home/astrolab/Spring_24/<username>``  (both of these are visible from all machines).

#### Changing your password

The first time that you log in, you should change your password.  To do so, log into ``kirk`` by typing the following into a terminal:
```
ssh <username>@kirk.astro.sunysb.edu
```
replacing _<username>_ with your personal username. Use the ``passwd`` command.  **Make sure to select a complex password and to keep it password safe!**  
Our computers are under constant attack from outside - please do not make the system vulnerable.  

#### Data computers

The two most powerful machines in the Astro Computing Lab, ``uhura`` and ``vulcan``, have been set up with all required software.  
You can work on them by logging in remotely, e.g. from one of the other computers in the lab, or your own laptop (see below). 

#### Where to put your data

We have a large disk to contain your data, which is separate from your ``home`` directory.  The disk space allocated to
is mounted under
```
/home/astrolab/Spring_24/<username>
```
where again you have to replace _<username>_ with your personal username. The path is not accessible from ``kirk``,  ``uhura`` or ``vulcan``.

**Also make sure to back up your data, and your scripts(!), somewhere else, e.g. your google drive!**

### Remote log-ins

You can use your own laptop to remotely access (via ``ssh``) the computers in the lab (you will want to log into ``uhura`` or ``vulcan`` directly), or one of the computers in the lab to log onto ``uhura`` / ``vulcan`` / ``kirk``, etc.  
The instructions depend somewhat on your operating system (the computers in the lab all run Linux):

#### Linux

To log in _with window formatting_, type:
```
ssh <username>@uhura.astro.sunysb.edu -X
```
The "-X" should allow window formatting.  To test this, open a ds9 window:
```
ds9 &
```
If this does not work, try "-Y" instead of "-X".  <!--For instructions on how to set up ssh with window formatting on Windows, see below.-->

#### Mac OS

Mac is also ``X``-based, but needs to have ``X11`` (the window system that Linux uses) installed.  
In newer Mac OS versions, you need to install this yourself by installing [XQuartz](https://www.xquartz.org/).  
In ``XQuartz`` you can open a ``Terminal`` (in the ``Applications`` menu), from which you can use the same commands as described above for Linux systems.

#### Windows

See below.

## Your own laptop

You can use your own laptop to log into ``uhura`` and ``vulcan``, see above.  
In addition, all software required for class is freely available.  
If you are running Linux or Mac OS X, you should be able to install it on your own laptop / computer.   For Windows, see below.


## _Help! I'm on Windows..._

### Windows Subsystem for Linux
You can install an [ubuntu shell](https://learn.microsoft.com/en-us/windows/wsl/install) that operates like a standard linux shell (so the instructions above apply) while staying in the normal Windows operating system (need to be on Windows 10 or later). **This is an extremely convenient option and makes science on Windows much easier**:

#### WSL Setup
On PowerShell: `wsl --install`.

Run `ubuntu` in any terminal and voilà! This may take a few minutes to set-up the first time but afterwards should boot up in seconds.


### Remote login to astro computers from Windows
To setup an SSH connection from a Windows machine, do the following:

* Download and install PuTTY: click on "putty.exe" [here](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
* Download and install Xming: [here](https://sourceforge.net/projects/xming/files/Xming/6.9.0.31/Xming-6-9-0-31-setup.exe/download) 
* Launch Xming and open PuTTY. Under "host" type _uhura.astro.sunysb.edu_. Under "Category:" on the left hand side, click the "+" sign next to SSH. Then under X11, click the box next to "enable X11 forwarding"
* go back to "Session," type a session name under "Saved Sessions" and click "Save." 
* click "Open" at the bottom of the screen to start your session.  Enter your username and password as directed.
* check that everything is working by typing _ds9_ into the command line.  A new window should appear.

Once your session information is saved in PuTTY, you can login using the following steps:
* Launch Xming and PuTTY
* in PuTTY, click on the name of your saved session and then "Load"
* Click "Open" and enter your username and password

### Installing Linux software on a Windows machine

The cleanest solution is to partition your hard drive and install Linux in parallel with Windows.  
Alternatively, you can try an emulator:

#### VirtualBox

Lately, we have had most success with [VirtualBox](https://www.virtualbox.org/).

#### CosmoBox

[CosmoBox](http://cosmologist.info/CosmoBox/) comes with python and LaTeX pre-installed and allows you to work data files without loading them into the virtual environment; they get stored on your local machine.  To install, follow the bullet points under "CosmoBox Desktop."  Once you get CosmoBox running, you can refer to the Linux guidelines above!

