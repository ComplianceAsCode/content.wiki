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
  * Port single_user_auth to RHEL/7 & Fedora
  * Add dconf login banner OVAL checks for RHEL/7 & Fedora
  * [RHEL/7, Fedora] Update password quality checks to use libpwquality
  * [RHEL/7] New OVAL check for Set Account Expiration Following Inactivity

* New remediations:
  * [RHEL/6] Uninstall net-snmp Package, Uninstall httpd Package, Uninstall dovecot Package
  * [RHEL/6] Disable Bluetooth Kernel Modules
  * [RHEL/6] Add nodev / nosuid / noexec Option to /dev/shm
  * [RHEL/6] Bind Mount /var/tmp to /tmp
  * [RHEL/6] Set GNOME Login Inactivity Timeout, GNOME Desktop Screensaver Mandatory Use,
  * [RHEL/6] Enable Screen Lock Activation After Idle Period, Implement Blank Screensaver
  * [RHEL/6] gconf rule's remediations
  * [RHEL/6] Enable GUI Warning Banner, Set GUI Warning Banner Text, Disable the User List
  * [RHEL/6] New remediations for audit rules (chmod, fchmod, fchmodat, chown, fchown, lchown, fchownat, setxattr, lsetxattr, fsetxattr, removexattr, lremovexattr, fremovexattr, adjtimex, settimeofday, and stime system calls)
  * [RHEL/6, RHEL/7] New remediation for 'Ensure Red Hat GPG key installed'
  * [RHEL/6] New remediation for Record Events that Modify User/Group Information
  * [RHEL/6] New remediation for Record Events that Modify the System's Mandatory Access Controls
  * [RHEL/6] New remediation for Ensure audit Collects System Administrator Actions
  * [RHEL/6] New remediation for Disable IPv6 Networking Support Automatic Loading
  * [RHEL/6] New remediation for Disable Support for RPC IPv6
  * [RHEL/6] New remediation for Ensure audit Collects Information on Kernel Module Loading and Unloading
  * [RHEL/6] New remediation for Ensure audit Collects Information on Exporting to Media
  * [RHEL/6] New remediation for Ensure auditd Collects Unauthorized Access Attempts to Files
  * [RHEL/6] New remediation for Record Attempts to Alter Time Through clock_settime
  * [RHEL/7] New remediation for Package rsh-server Removed
  * [RHEL/7] New remediation for Verify /etc/grub.conf User Ownership
  * [RHEL/7] New remediation for Verify /etc/grub.conf Group Ownership
  * [RHEL/7] New remediation for Verify /boot/grub/grub.conf Permissions
  * [RHEL/7] New remediation for Require SMB Client Packet Signing, if using smbclient
  * [RHEL/6] New remediation for Make the auditd Configuration Immutable
  * [RHEL/6] New remediation for Disable Ctrl-Alt-Del Reboot Activation
  * [RHEL/6] New remediation for Add nodev Option to Non-Root Local Partitions
  * [RHEL/6] New remediation for Ensure auditd Collects Information on the Use of Privileged Commands

Bugfixes:
* [RHEL/7] Update system permissions (ext4 to xfs)
* [RHEL/7] Change Openswan to Libreswan
* [RHEL/6, RHEL/7] Update audit-syscall-check-macro
* [RHEL/7] manual page update
* [RHEL/7, Fedora] Specify exact profile names when generating HTML guides
* [RHEL/6] Fix OOM killer termination of oscap probe_file process
* [RHEL/6, RHEL/7, Fedora] Updated DISA SRG & CCI URLs to point to proper locations
* [RHEL/7] Remove restorecond OVAL checks
* OVAL fixes:
  * [RHEL/6, RHEL/7, Fedora] Ensure all SGID Executables Are Authorized
  * [RHEL/6] Fix OVAL check for Disable Accepting IPv6 Router Advertisements false-positive
  * [RHEL/6] Fix OVAL check for Disable Core Dumps for All Users
  * [RHEL/6] Fix OVAL checks for Add nodev Option to Removable Media Partitions, Add nosuid Option to Removable Media Partitions, Add noexec Option to Removable Media Partitions
  * [RHEL/6] Fix OVAL check for Disable Ctrl-Alt-Del Reboot Activation

* Remediation script fixes:
  * [RHEL/6, RHEL/7] Limit Password Reuse
  * [RHEL/6] Modify services & chkconfig remediation scripts to use full paths
  * [RHEL/6, RHEL/7] Set Deny for Failed Password Attempts
 