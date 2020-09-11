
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