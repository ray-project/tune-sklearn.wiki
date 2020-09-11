Welcome to the tune-sklearn wiki!

# Release instructions

1. Create a branch cut (create a new branch called `release/x.x.x`)
2. Update the version in `setup.py` and merge on release branch
3. On master, update the version in `setup.py` to 1 version ahead of branch
4. Set a tag on the release branch and create a release on Github.
5. Create the wheels from release branch and publish on Pip.