1. Make sure the milestone for the version you are releasing has no open tickets, if tickets are open move them to the next milestone
2. git pull, make sure you have a clean working directory
3. Check the VERSION file, make sure it has the version you are about to release
4. Verify that Jenkins builds and tests the version in git successfully
5. Build the content using `make`
6. Test all the datastreams on their target platforms, test sanity (no validation issues) as well as functionality (evaluate + remediate)
7. Check whether `make zip` builds a zip file successfuly
8. tag the release - `git tag 0.1.xy`
9. `git push --tags`
10. Close the GitHub milestone for the version you just tagged, click "close"
11. Run `make zip`
12. Create release notes, recommended sources: `git log`, list of tickets targeted at the version milestone
13. Edit the github release tag, add release notes, upload zips from `make zip` - there will be 2 ZIP files, one for OVAL 5.11 and one for OVAL 5.10, we consider OVAL 5.11 the default but a lot of users *need* SDS with SCAP 1.2 / OVAL 5.10
14. Announce on scap-security-guide and open-scap mailing lists, announce on twitter
15. Fedora updates