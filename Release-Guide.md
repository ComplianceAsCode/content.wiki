1. Make sure the milestone for the version you are releasing has no open tickets, if tickets are open move them to the next milestone
2. git pull, make sure you have a clean working directory
3. Check the VERSION file, make sure it has the version you are about to release
4. Verify that Jenkins builds and tests the version in git successfully
5. Build the content using `make`
6. Test all the datastreams on their target platforms, test sanity (no validation issues) as well as functionality (evaluate + remediate)
7. Check whether `make zip` builds a zip file successfuly
8. tag the release - `git tag 0.1.xy`
9. `git push --tags`
10. Run `make zip`
11. Edit the github release tag, add release notes, upload zips from `make zip`
12. Announce on scap-security-guide and open-scap mailing lists
13. Fedora updates