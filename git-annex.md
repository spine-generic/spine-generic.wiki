# Contributing to spine-generic database

The following documentation applies to these repositories:
- https://github.com/spine-generic/data-single-subject
- https://github.com/spine-generic/data-multi-subject

To submit changes -- update `participants.tsv` table, new images and/or manual ground truths (e.g., spinal cord segmentations, disc labels, etc.) -- please fork the dataset repository and submit a pull request. 

Depending if you would like to update text files (eg: `participants.tsv`) or images/ground truths, the process is different because of the existence of `git-annex` and Amazon S3 in the mix.

## Text files (`*.txt`, `*.json`, `*.tsv`, etc.)

XXX

## Images (`*.nii.gz`)

Contributing to images is only possible to members of the NeuroPoly lab (we are [working on a strategy](https://github.com/spine-generic/data-multi-subject/issues/3) for non-members). 

The procedure below uses the syntax for the "data-multi-subject". If you are working on another database, just replace the name with the correct repository name.

1. Contact [@jcohenadad](https://github.com/jcohenadad) to get Amazon S3 credentials to the cloud storage used for the NifTi files.
```
export AWS_ACCESS_KEY_ID="..." AWS_SECRET_ACCESS_KEY="..."
```

2. Fork this repository.
3. Add your fork as a remote:
```
# in your local copy, assuming you already followed the download instructions in README.md
git remote add yourusername git@github.com:yourusername/data-multi-subject.git
git annex sync yourusername
```
4. Start a branch:
```
git checkout -b your-changes
```
5. Make your changes. Use the usual git commands (`git add -u`, `git add [filename]`, `git rm [filename]`, etc) to apply them.
6. Commit them as usual to git:
```
git commit
```
7. Publish:
- If you are using a fork:
  ```
  git annex sync --content amazon
  git annex sync yourusername
  ```
- If you have cloned this repository (for admin only)
  ```
  git annex sync --content
  ```  

8. Go to https://github.com/yourusername/data-multi-subject and click the Pull Request button.
