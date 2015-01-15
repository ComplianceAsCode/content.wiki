SCAP Security Guide version 0.1.20 Release Notes:
--------------------------------------------------

Tarballs:
  * [GitHub archive:](https://github.com/OpenSCAP/scap-security-guide/archive/v0.1.20.tar.gz)
  * [SSG Repos archive:](http://repos.ssgproject.org/sources/scap-security-guide-0.1.20.tar.gz)

Release highlights:
* Assemble remediation scripts for USGCB profile for Red Hat Enterprise Linux 6 Server
* Add USGCB profile kickstart support for Red Hat Enterprise Linux 6 Server
* Modify SCAP Security Guide code base towards wider universality & reusablement

Enhancements:
* PROD variable support across Makefiles
* Merge all python scripts into /shared directory
* Add bash template Makefiles for OpenStack & RHEV products
* [RHEL/7] Initial firewalld XCCDF section
* New OVAL checks:
  * [RHEL/7] Add sysctl kernel IPv6 check
  * [RHEL/7, Fedora] Port ExecShield checks
  * [RHEL/7, Fedora] Update gconf OVAL and XCCDF to dconf and GNOME3
  * [RHEL/6, RHEL/7, Fedora] New OVAL check for multiple NTP servers
  * [RHEL/6, RHEL/7, Fedora] Make NTP remote server OVAL check shared
  * [RHEL/6, RHEL/7, Fedora] No netrc files OVAL check
  * [RHEL/6, RHEL/7, Fedora] securetty OVAL check
  * [RHEL/6, RHEL/7, Fedora] Ensure that Root's Path Does Not Include World or Group-Writable Directories

* New remediations:
  * [RHEL/6] Uninstall net-snmp Package, Uninstall httpd Package, Uninstall dovecot Package
  * [RHEL/6] Disable Bluetooth Kernel Modules
  * [RHEL/6] Add nodev / nosuid / noexec Option to /dev/shm
  * [RHEL/6] Bind Mount /var/tmp to /tmp
  * [RHEL/6] Set GNOME Login Inactivity Timeout, GNOME Desktop Screensaver Mandatory Use,
  * [RHEL/6] Enable Screen Lock Activation After Idle Period, Implement Blank Screensaver
  * [RHEL/6] gconf rule's remediations
  * [RHEL/6] Enable GUI Warning Banner, Set GUI Warning Banner Text, Disable the User List

Bugfixes:
* OVAL fixes:
  * Ensure all SGID Executables Are Authorized
* [RHEL/6, RHEL/7] Update audit-syscall-check-macro
* remediation script fixes:
  * Limit Password Reuse
  * Set Deny for Failed Password Attempts
 
* [RHEL/7] manual page update
* [RHEL/7, Fedora] Specify exact profile names when generating HTML guides
