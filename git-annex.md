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

1. Contact [@jcohenadad](https://github.com/jcohenadad) to get GitHub access, and AllianceCan credentials for the [Arbutus Object Store](https://docs.alliancecan.ca/wiki/Arbutus_object_storage#Establishing_access_to_your_Arbutus_Object_Store) for the "def-jcohen-dev" project.

   * For Github, you should be a contributor member of the dataset's repository.

     This is needed because you need to write to the `git-annex` branch **in this repository** to publish the new/changed images.

   * The AllianceCan credentials are for cloud storage used for the NifTi files.

     You will need to provide your AllianceCan credentials (a pair of 32-hex-digit strings) to `git-annex` by running

     ```
     export AWS_ACCESS_KEY_ID="..." AWS_SECRET_ACCESS_KEY="..."
     ```

     before enabling the `git-annex` remote. (This only needs to be done once per repository, because `git-annex` will store the credentials internally.)

2. Download the current version of the dataset, if not already done from a previous time:

    ```
    git clone git@github.com:spine-generic/data-multi-subject.git
    cd data-multi-subject
    ```

3. Start a branch:

   ```
   git checkout -b the-name-of-your-branch
   ```

4. Make your changes. Use the usual git commands (`git add -u`, `git add [filename]`, `git rm [filename]`) to apply them.

5. Commit them as usual to git:

   ```
   git commit
   ```

6. Publish:

   ```
   git annex enableremote computecanada-private       # if not already done
   git annex copy --all --to computecanada-private    # upload image files to AllianceCan
   git push origin the-name-of-your-branch git-annex  # push both branches!
   ```

7. `git push` will usually give you a link to make a Pull Request. If you miss it, go to the project's page at https://github.com/spine-generic/data-multi-subject and click the Pull Request button.

   > ⚠️ Remember to use a different link if you're working on a different dataset