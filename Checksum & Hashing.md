# Checksum & Hashing

### Generating Hashes

Select files and folders, right-click and select **Checksum > (HashType)** from context menu.

![](images/v18.2/checksum_options.png)

Hashes are generated using GLib functions and have no external dependencies.

Generated hashes are displayed in a new tab. 

- Select any file to copy checksum to clipboard.
- Select multiple files to copy both file path and hash to clipboard.
- Click **Save** button at bottom of list to save results to a file. 

The saved file contains relative paths and file names. It must be saved in same location relative to the files from which it was generated.

![](images/v18.2/checksum_generate_results.png)



### Verify Hashes

Simply double-click and open files with **.md5, .sha1, .sha2, .sha256, .sha512** extensions. Hashes will be re-calculated and verified, and results will be displayed in a new tab.

![](images/v18.2/checksum_verify_results.png)



A summary dialog is displayed after verification is complete.

![](images/v18.2/checksum_verified.png)

![](images/v18.2/checksum_failed.png)



Use the dropdown below the window to filter files by result.

* **OK** - Hash matches the file
* **CHANGED** - Hash does not match the file
* **MISSING** - File was not found on disk

Click the **Export CSV** button to save the results as a CSV file.



