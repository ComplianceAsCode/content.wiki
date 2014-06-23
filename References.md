While the SCAP Security Guide project was initially started to author content for the U.S. Military and Intelligence communities, usage has greatly expanded into healthcare, aviation, telecom, and several other industries. While not comprehensive, below is a listing of known uses:

* Red Hat uses SSG for continuous monitoring of their openshift.com infrastructure, and has since 2012. Here's a [blog posting](https://www.openshift.com/blogs/red-hats-openshift-and-scap-%E2%80%93-paas-security-at-its-best) from Tim Kramer, the OpenShift Security Lead. 

* In 2013, Red Hat joined Lockheed Martin's [Cyber Alliance](http://www.lockheedmartin.com/us/news/press-releases/2013/october/isgs-cyber-security-alliance-1030.html). Together, LMCO and Red Hat open sourced the previously classified RHEL6 baseline for the DoD Centralized Super Computing Facility, which received an ATO under the ICD 503 process, utilizing the CNSSI 1253 cross domain overlay. The code was put into the [CSCF-RHEL6-MLS](https://github.com/OpenSCAP/scap-security-guide/blob/master/RHEL/6/input/profiles/CSCF-RHEL6-MLS.xml) profile.

* Through collaboration with DISA FSO, NSA's Information Assurance Directorate, and Red Hat, SSG serves as Red Hat's upstream for U.S. Department of Defense Security Technical Implementation Guides (STIGs). Backstory is available [on Shawn Wells' blog](http://blog-shawndwells.rhcloud.com/dont-miss-the-point-of-the-rhel6-stig/).

* A few university students [have started receiving homework](http://content.hccfl.edu/pollock/AUnixSec/Proj-C-Harden.htm) to install & scan systems via SSG.

* Through sponsorship from the U.S. Navy, SSG served as the upstream of the [U.S. Government's implementation guide to JBoss EAP5](http://web.nvd.nist.gov/view/ncp/repository/checklistDetail?id=430).

* Working with Amazon, SSG open sourced the RHEL6 baseline for [CIA's C2S environment](http://www.informationweek.com/cloud/infrastructure-as-a-service/amazon-again-beats-ibm-for-cia-cloud-contract/d/d-id/1112211?). This profile was based off the Center for Internet Security's 
Red Hat Enterprise Linux 6 Benchmark, v1.2.0, and while built for a U.S. Intelligence deployment, is applicable to all commercial entities who follow CIS v1.2.0. The code [can be found here](https://github.com/OpenSCAP/scap-security-guide/blob/master/RHEL/6/input/profiles/C2S.xml).

