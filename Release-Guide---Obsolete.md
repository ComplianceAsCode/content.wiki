# Warning - This guide is obsolete

### Refer to https://github.com/ComplianceAsCode/content/tree/master/release_tools for how to make a release

<br/>

 1.  Make sure the [milestone](https://github.com/ComplianceAsCode/content/milestones) for the version you are releasing has no open tickets. If tickets are open move them to the next milestone.
 2. Make sure you are in the master branch and have the latest version. Run `git checkout master` and then `git pull`. Make sure you have a clean working directory, run `git status` and check if everything is okay.
 3. Check the ```CMakeLists.txt``` file from project's root directory and make sure it has the version you are about to release. Check variables such as: `SSG_MAJOR_VERSION`, `SSG_MINOR_VERSION`, `SSG_PATCH_VERSION`. It is most likely that only the `SSG_PATCH_VERSION` needs to be changed for a new release.
 4. Verify that Jenkins builds and tests for the latest commit in git successfully finish. (I should be sufficient if jenkins jobs are "green")
    * [Build](https://jenkins.complianceascode.io/job/scap-security-guide/)
    * [SCAPVal 1.2](https://jenkins.complianceascode.io/job/scap-security-guide-scapval-scap-1.2/)
    * [SCAPVal 1.3](https://jenkins.complianceascode.io/job/scap-security-guide-scapval-scap-1.3/)

 5. Verify that ```make package_source``` works, from project's root directory, run following commands:

```
$ cd build/
$ cmake ../
$ make package_source
```
 6. Build and validate all content using `ctest`, from project's root directory, run following commands:

```
$ cd build/
$ cmake ../
$ make -j4
$ ctest -j4
$ cmake -DSSG_TARGET_OVAL_MINOR_VERSION:STRING=10 ../
$ make -j4
$ ctest -j4
```
 7. Test some datastreams on their target platforms. Test sanity (no validation issues) as well as functionality (evaluate + remediate). Load randomly chosen SSG guide from ```build/guides``` and verify it looks safe
 8. Check whether `make zipfile` builds a zip file successfully (for both OVAL-5.10 and OVAL-5.11). Also check jenkins jobs:
    * https://jenkins.complianceascode.io/job/scap-security-guide-nightly-zip/
    * https://jenkins.complianceascode.io/job/scap-security-guide-nightly-oval510-zip/
 9. Check STIG ids: `cd build; PYTHONPATH=.. ../build-scripts/profile_tools.py stats -b ./ssg-rhel7-xccdf.xml --missing-stig-ids` for rhel6 and rhel7, optionally for others. Look for `** rules of 'XYZ' profile missing STIG IDs: ? of ? have them`. Make sure every rule missing a stig ID really doesn't have it.
 10. Run `PYTHONPATH=. utils/generate_contributors.py` to refresh contributor lists and commit it
 11. Tag the release - `git tag -a v0.1.xy`
 12. `git push --tags` (this will create new release on GitHub)
 13. Close the GitHub milestone for the version you just tagged, click "Close"
 14. Run `make package_source` to generate source tarball to upload
 15. Trigger build of zipfiles in Jenkins
     * Download the zipfiles and rename them.  
The OVAL-5.11 ZIP name will have the form ```scap-security-guide-0.1.xy.zip```, while the OVAL-5.10 ZIP name will have the form ```scap-security-guide-0.1.xy-oval-5.10.zip```.
 16. Trigger the build for static docs, see https://jenkins.complianceascode.io/job/static_openscap_docs/
 17. Create release notes, recommended sources: `git log`, list of tickets targeted at the version milestone (preferred way is to copy the template from previous release, fill it with new data [list of bug fixes / features], but keep the form of the release notes)
 18. If some of the changes within the release <b>introduced a new profile</b> for some of the SCAP Security Guide products, <b>add a mention about this new profile also into</b> [Choosing Policy page](https://www.open-scap.org/security-policies/choosing-policy/) (section ```Security policies available in the SCAP Security Guide```) of the [OpenSCAP portal](https://www.open-scap.org/),
 19. Edit the github release [page](https://github.com/ComplianceAsCode/content/tags)
     * Add the release notes
     * Upload source tarball from `make package_source`
     * Upload zipfiles, there will be 2 ZIP files, one for OVAL 5.11 and one for OVAL 5.10.  
We consider OVAL 5.11 the default but <b>a lot of users still need SDS with SCAP 1.2 / OVAL 5.10</b>
 20. Upload the Ansible roles to Ansible galaxy
```
$ cmake ../
$ make -j4
$ PYTHONPATH=../ ../utils/upload_ansible_roles_to_galaxy.py --build-roles-dir ./roles/
```
(if it says 404 it most likely means you haven't authenticated successfully)

 21. Login into https://galaxy.ansible.com/, and import all Playbooks.
 21. Announce on [scap-security-guide](https://lists.fedorahosted.org/admin/lists/scap-security-guide.lists.fedorahosted.org/) and [open-scap](https://www.redhat.com/mailman/listinfo/open-scap-list) mailing lists. Announce on twitter via [@OpenSCAP](https://twitter.com/openscap)
 22. Submit Fedora updates, check:
     * the [Package Maintenance Guide](https://fedoraproject.org/wiki/Package_maintenance_guide)
     * and [Package Update How To](https://fedoraproject.org/wiki/Package_update_HOWTO)
 23. Do build for COPR repository: https://copr.fedorainfracloud.org/coprs/openscapmaint/openscap-latest/builds/
 24. Bump version in the git repo in `CMakeLists.txt`