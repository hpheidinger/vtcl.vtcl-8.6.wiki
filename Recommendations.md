We recommend the use of **ActiveTcl-8.6** by **ActiveState Software Inc**

The Community-Edition is free for personal use and developmnt as long as
you do not redistribute ActiveTcl in part or in whole or for development
of commercial products. 
For details of the license terms see their web site at: http://www.activestate.com

But vTcl -of course- also works with the TCL/TK from your system distribution
or a 'homebrew' TCL/TK installation compiled from sources that can be found
at SouceForge.

ActiveTcl is easy to install and can be maintained with its internal 
'teacup' package manager as you do with 'yum' (RHEL, Fedora, CentOS)
or 'apt' (Debian, Ubuntu).

After installation of ActiveTcl-8.6 from the installation package it lives
in /opt/ActiveTcl-8.6

Include '/opt/ActiveTcl-8.6/bin/' in your systems search path
so that 'tclsh' and 'wish' will be first found in the ActiveTcl
installation; i.e. 'export PATH=/opt/ActiveTcl-8.6/bin/:$PATH'
some where in the system the user profile. (/etc/profile or ~/.profile)

Then ActiveTcl provides you with 'tclsh' and 'wish', the 'teacup'
package manager for the ActiveTcl environment and some other tools.

After installation run: 'teacup update'
... and be patient - that takes over an hour ...

***

*     [root@hphws ~]# ls -l /opt/ActiveTcl-8.6/bin/
*     total 10092
*     -rwxrwxr-x 1 root root 2584387 Nov 29  2014 base-tcl8.6-thread-linux-x86_64
*     -rwxrwxr-x 1 root root 3544571 Nov 29  2014 base-tk8.6-thread-linux-x86_64
*     -rwxr-xr-x 1 root root    8649 Feb  3 01:05 tclsh
*     -rwxr-xr-x 1 root root    8649 Feb  3 01:05 tclsh8.6
*     -rwxr-xr-x 1 root root  377573 Feb  3 01:05 tclvfse
*     -rwxr-xr-x 1 root root 3544959 Nov 29  2014 teacup
*     -rwxr-xr-x 1 root root  197751 Feb  3 01:05 tkcon
*     -rwxr-xr-x 1 root root    9896 Feb  3 01:05 wish
*     -rwxr-xr-x 1 root root    9896 Feb  3 01:05 wish8.6

***
