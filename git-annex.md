# Contributing to spine-generic database

The following documentation applies to these repositories:
- https://github.com/spine-generic/data-single-subject
- https://github.com/spine-generic/data-multi-subject

To submit changes -- update `participants.tsv` table, new images and/or manual ground truths (e.g., spinal cord segmentations, disc labels, etc.) -- please fork the dataset repository and submit a pull request. 

Depending if you would like to update text files (eg: `participants.tsv`) or images/ground truths, the process is different because of the existence of `git-annex` and Amazon S3 in the mix.

All new data should be added in the `sourcedata` folder. Then the script [process_data.sh](https://github.com/spine-generic/spine-generic/blob/v2.8/process_data.sh) will be run to include the preprocessed images in the root folder.

## Prerequisites

You need `git` and `git-annex` installed. See our [install cheatsheet](https://intranet.neuro.polymtl.ca/geek-tips/git-annex.html#installation) for details, and pay attention to [the config settings](https://intranet.neuro.polymtl.ca/geek-tips/git-annex.html#global-git-config).

## Metadata (`*.txt`, `*.json`, `*.tsv`, etc.)

For these files, you may use the usual git workflow.

1. (if not a member of the project) Click the 'Fork' button on the dataset

1. Download from your copy

    ```
    git clone git@github.com:yourusername/data-multi-subject.git
    cd data-multi-subject/
    ```

2. Start a branch

    ```
    git checkout -b your-changes
    ```

2. Make your changes.

3. Publish

    ```
    git add .
    git commit
    git push
    ```

4. Submit a Pull Request to the project.

## Images (`*.nii.gz`)

> ⚠️ Contributing to images (and also to labels under `derivatives`) directly is only possible to members of the NeuroPoly lab (we are [working on a strategy](https://github.com/spine-generic/data-multi-subject/issues/3) for non-members).

The procedure below uses the syntax for the "data-multi-subject". If you are working on another database, just replace the name with the correct repository name.

1. Contact [@jcohenadad](https://github.com/jcohenadad) to get Amazon S3 and GitHub access.

    2. The Amazon credentials are for cloud storage used for the NifTi files.

        The amazon user must have been created (by the administrator) with the appropriate IAM policy(s) attached:

        * `READ_WRITE_S3_data-single-subject---spine-generic---neuropoly`
        * `READ_WRITE_S3_data-multi-subject---spine-generic---neuropoly`

        You will need to provide your AWS credentials (`user menu in the top right corner` --> `Security credentials` --> scroll down to the `Access keys` section and create a new access key) to `git-annex` by running

        ```
        export AWS_ACCESS_KEY_ID="..." AWS_SECRET_ACCESS_KEY="..."
        ```

        before uploading with `git annex copy`.

    1. Github you should be a contributor member of the dataset's repository.

        This is needed because you need to write to the `git-annex` branch **in this repository** to publish the new/changed images.

2. Download the current version of the dataset, if not already done from a previous time:

    ```
    git clone git@github.com:spine-generic/data-multi-subject.git
    ```

2. Start a branch:

    ```
    git checkout -b your-changes
    ```

3. Make your changes. Use the usual git commands (`git add -u`, `git add [filename]`, `git rm [filename]`) to apply them.

4. Commit them as usual to git:

    ```
    git commit
    ```

5. Publish:

    ```
    git annex enableremote amazon public=no   # enable write access just for you
    git annex copy --to amazon                # upload data to the amazon mirror
    git annex enableremote amazon public=yes  # re-enable read access for everyone else
    git annex sync --no-content --only-annex  # upload annex metadata
    git push                                  # upload your branch
    ```

8. `git push` will usually give you a link to make a Pull Request. If you miss it, go to the project's page at https://github.com/spine-generic/data-multi-subject and click the Pull Request button.


    > ⚠️ Remember to use a different link if you're working on a different dataset