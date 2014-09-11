# Enabling Repositories for Download and Install

### Red Hat Enterprise Products

### Fedora
1. Should already be enabled for download and installation. Skip to the Installing section.

### CentOS, Scientific Linux Repositories
1. Enable the Extra Packages for Enterprise Linux (EPEL) repository by installing the epel-release RPM. This is available at ​http://dl.fedoraproject.org/pub/epel/6/x86_64/repoview/epel-release.html. 

# Installing 

Depending on previously installed packages, the SCAP Security Guide package will also download dependencies (namely, `openscap-utils`).

    `$ sudo sh -c "yum install scap-security-guide"`

See the [​Usage Guide] for how to use the project. 