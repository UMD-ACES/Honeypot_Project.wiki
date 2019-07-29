## Please follow the following instructions:

For both Honeypot Project and MITM folder:
* Run `git pull origin master`
  * If you run into an issue that says: "your local changes will be overwritten by merge", then follow the following instructions:
  * Run `git status`
  * Add all the files that have been modified using `git add <file>` (you may need to specify the directory to the file
  * Run `git commit`, type in "Modifications" and save and exit the file
  * Run `git pull origin master` and it should work.
  * If you have an issue that says you have a conflict in one or more files. You will need to resolve the conflicts by editing the files. Make sure all of the MITM code is there by looking into the [MITM repository](https://github.com/UMD-ACES/MITM)
  * Add all the conflicting files using `git add <file>`
  * Finally, run `git commit` and save and exit the file