# Contributing to spine-generic database

The following documentation applies to these repositories:
- https://github.com/spine-generic/data-single-subject
- https://github.com/spine-generic/data-multi-subject

To submit changes -- new images and/or manual ground truths (e.g., spinal cord segmentations, disc labels, etc.) -- please fork the dataset repository and submit a pull request.
The process is a little bit unusual because of the existence of `git-annex` and Amazon S3 in the mix.

The procedure below applies to "data-multi-subject". If you are working on another database, just replace the name with the correct repository name.

## If you are a member of the lab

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

## If you are an external contributor.

We haven't yet worked out the best way to support this. See: https://github.com/spine-generic/data-multi-subject/issues/3


# Add users to AWS (for admin)

Connect to AWS S3:
https://s3.console.aws.amazon.com/s3/home?region=ca-central-1#

Go to Users:
https://console.aws.amazon.com/iam/home?region=ca-central-1#/users
Enter a desired username (eg jondoe)
Check: Programmatic access
Click "add", and then "Add to group: admin"
Skip the "tag" page,
Click "create user". A page appears, the the KEY and Secret Key. 

# Some notes about git-annex

Config for git-annex is in .git/config:
~~~
[core]
	repositoryformatversion = 0
	filemode = true
	bare = false
	logallrefupdates = true
	ignorecase = true
	precomposeunicode = true
[remote "origin"]
	url = https://github.com/spine-generic/data-multi-subject.git
	fetch = +refs/heads/*:refs/remotes/origin/*
	annex-ignore = true
[branch "master"]
	remote = origin
	merge = refs/heads/master
[annex]
	uuid = 5cdba4fc-8d50-4e89-bb0c-a3a4f9449666
	version = 8
[filter "annex"]
	smudge = git-annex smudge -- %f
	clean = git-annex smudge --clean -- %f
[remote "amazon"]
	annex-s3 = true
	annex-uuid = 5a5447a8-a9b8-49bc-8276-01a62632b502
~~~

# Load git-annex 8 on compute canada

~~~
module load StdEnv/2020  && \
module load git-annex
# sync repository (amazon -> local)
git-annex sync --no-push
~~~


# Troubleshooting `git-annex`

## For users

#### Any git-annex error

`git-annex` changes fairly rapidly. In order to be able to work with this dataset you must have an up to date copy of `git-annex`. If you have problems, first check that you have an up to date version: we've tested with `git-annex` 8.20200617 and newer.

**Particularly** if you are on a Debian system (including Ubuntu, Kubuntu, Mint) there is a good chance you have 6.x, which is not going to work.

On Windows and Linux, we recommend getting it from `conda`. [Install `conda`](https://docs.conda.io/en/latest/miniconda.html) and then run

```
conda install -c conda-forge git-annex
```

On macOS, we recommend using `brew`: [Install `brew`](https://brew.sh/) and then run

```
brew install git-annex
```

or, failing any of those options, [compile it from source](https://git-annex.branchable.com/install/fromsource/).

#### "a cosmetic problem affecting git status"

Sometimes the `git-annex` filter will glitch. It will give you a warning in these cases, and a suggested solution. It does prevent git from doing most of its operations correctly however, despite `git-annex` calling it "cosmetic".

To fix:

```
git status | sed -n 's/modified://p' | xargs git update-index -q --refresh
```

This doesn't touch file contents, so it should be safe to run anytime.


## For dataset administrators

#### Resetting git-annex

git-annex writes to a lot of places: the `git-annex` branch, .git/annex (including several sqlite databases?), .git/config, and .git/info/attributes. To get rid of it without getting rid of the complete repo, you can use

```
git annex uninit
```

#### Resetting an S3 bucket

To fully delete a S3 bucket, use `aws` (`pip install awscli`). Give it your credentials and run:

```
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET --region ca-central-1
```

But this is a complete wipe. If you just need to reset it so you can rerun `git annex initremote`, it is enough to do:

```
aws s3 rm s3://data-multi-subject---spine-generic---neuropoly/annex-uuid
```

Hopefully, erasing all the data won't be something we need to do that often, but there it is if we need to.