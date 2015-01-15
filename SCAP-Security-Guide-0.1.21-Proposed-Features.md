
This page lists proposed features that should be implemented in the upcoming SCAP Security Guide 0.1.21 release:
* add testing kickstart for USGCB supercompliance and subcompliance
* verify all (or at least majority) of RHEL-6 OVAL checks report appropriate results at:
  * supercompliance (system is set stronger than required) setting - ensure USGCB profile OVAL checks still PASS even when system is configured more strictly than required
  * subcompliant (system is set weaker than required) setting - ensure USGCB profile OVAL checks FAIL when system does not meet the requirement
* verify all RHEL-6 USGCB profile rules have (unique) CCE identifiers assigned
* stabilization - fix tarball / RPM build warnings & messages about redundant OVAL objects
* perform RHEL-6 content review:
  * ensure XCCDF description match OVAL checks functionality for all rules
  * ensure configuration vs runtime checking - configuration testing being the base, runtime checks to be performed on voluntary base / upon request