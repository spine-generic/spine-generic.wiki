Steps for new releases:

- **Update `spinegeneric/__init__.py`**: Before creating the release, make sure to update the `version` in the init file.
- **Release name:** vMAJOR.MINOR:
  - MAJOR: Major changes to the code and/or data
  - MINOR: new data uploaded, minor changes to the code
- **Name convention**: When creating a new release on GH, always indicate the three numbers, even for new major or minor releases. E.g.: v3.0

Note: at the beginning, we went for the hybrid X.Y and X.Y.Z, but we then dropped X.Y.Z because on Github, the newer patch were appearing after the minor. E.g.: 2.1, then 2.1.1, then 2.0 (it should be 2.1.1, 2.1, 2.0), which was confusing.