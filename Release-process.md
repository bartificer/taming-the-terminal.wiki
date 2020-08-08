Steps to take to build a new release.

1. Make sure all issues are fixed for this release, committed and pushed
1. Update the version in 'release.json'
1. Commit the change
1. Push the commit
1. Tag the latest commit with the same version prefixed with 'v', so if 'release.json' contains '1.2', the tag must be 'v1.2'.
1. Push the tag
1. Check that the build script runs and builds a new version

# TODO - subsequent steps to take to make the release public
* update book in Apple Book Store
* tweet new release?
* send out new newsletter?