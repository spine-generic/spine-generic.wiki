- Make sure openneuro cli is properly installed and [configured](https://github.com/sct-pipeline/spine-generic/wiki/Openneuro-cli).
- Make sure you have the latest version of dataset_description.json and CHANGES in the local folder.
- To update Authors, please use the field Authors in dataset_description.json
- Remove the .DS_Store files before uploading:
  
  ```find . -name '.DS_Store' -type f -delete```

- Upload using openneuro command:

  ```openneuro upload -i --dataset ds001919 ~/duke/sct_testing/bids/spineGeneric_multiSubjects > log_upload-yyyymmdd-hhmm.txt```

- Save log file in new release of this repository. The tag of the repository should be the same release as in openeuro

- Create new snapshot.When prompted to list changes, indicate the changes that occured in the new version. Click once on submit (There's no progress bar, you'll have to wait for the webpage to redirect to the new snapshot version. Do not reclick on the button, because it might halt/block the snapshot.)
