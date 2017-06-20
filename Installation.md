## Software Requirements

These scripts have been tested on Solaris 8, Solaris 10, Red Hat Enterprise Server 5.1 and fedora Core 6. They should work on any Unix or Linux machine that supports the additional required software packages. They may work, but are untested, under any version of Windows.

The following software packages are required:

* Perl 5.8 (although later versions if 5.6 may work)
* Expat XML Parser

In addition, the following Perl modules are also required:

* Getopt::Long (this is a core module in recent versions of Perl)
* File::Copy (this is a core module in recent versions of Perl)
* Time::HiRes (this is a core module in recent versions of Perl)
* FindBin (this is a core module in recent versions of Perl)
* Encode (this is a core module in recent versions of Perl)
* LWP
* XML::Parser
* Date::Calc
* Archive::Zip
* Mail::Mailer

It is possible that the above modules may have additional dependencies. Perl is very good about informing of these however, so running the scripts should expose any missing dependencies.

## Installing the Scripts

Installing the scripts is as easy as unpacking them into a directory on your server. These scripts can be installed on the SFX server itself, although that is not recommended. If they are installed on the SFX server it is probably a good idea to place them in a directory outside of that used by SFX, to keep them safe from any changes the SFX update process might make.

Configuration information for all of the included scripts is kept in a single configuration file, sfx-tools.conf. Edit this file, changing the options to suit your environment. This file is well documented internally, and should hopefully be self explanatory.
