# Git Procedures
Some procedures for:
- [development](#development),
- [testing](#testing),
- [deploying](#deployment).

## Development
To find issues you can work on, you can use "is:issue -label:resolved is:open" to filter [issues that have not been resolved](https://github.com/circuitnederland/registrationform/issues?q=is%3Aissue+-label%3Aresolved+is%3Aopen) yet.

Development is normally done in the 'develop' branch. Or, if more appropriate, in a separate branch derived from develop if you would like to develop a new feature or to keep changes from a new developer apart for some time.

In Git Bash the currently active branch is visible in brackets at the end of the prompt. For example:
```
Pietje@my-pc MINGW64 /f/sites/htdocs/circuitnederland/registreren (master)
$
```

To switch the branch you are working in locally, you would do:
```
$ git checkout {branch-name}
```

For example, if you want to start working in the develop branch, you would do:
```
$ git checkout develop
```

When you are ready fixing something in your local environment, you would commit it to the develop branch, using something like this:
```
Pietje@my-pc MINGW64 /f/sites/htdocs/circuitnederland/registreren (develop)
$ git add -A
$ git commit
$ git push
```
### Conventions for development
* Always add a message to your commits. Use an imperative first line that describes what the commit will do when applied. For example "Change foo to use bar" or "Add new baz".
* Start the first line of the commit message with a capital. Do not end the first line with a dot. Think of it as a subject line.
* If your commit message needes more explanation, add a blank line after the first line and then type whatever text you need, thinking of this as a body with the first line as a subject.
* If your commit message is only one line, you can pass it to the git commit command with -m. You can configure git to open the editor of your choice if you do 'git commit' without -m, to create a commit message of more then one line. For example:
```
$ git config --global core.editor "'F:/Program Files/Notepad++/notepad++.exe' -multiInst -nosession"
```
* If your commit resolves an issue in GitHub, end the commit message body with 'Fixes #123', where 123 is the issue number.
* If your commit is part of a fix for an issue in GitHub but not a complete fix yet, you can use 'References #123' or 'Belongs to #123' in your commit message body. Note: including just '#123' is technically enough for GitHub to connect the commit with the issue. Using 'References #123' or 'Belongs to #123' is just a convention.
* If your commit resolves an issue in GitHub, manually add the label 'resolved' to the issue in GitHub. This makes it easier to filter issues that are ready for testing.
* If your fix involves changing something within Cyclos (this may be a configuration setting or a groovy script), you need to add a description of what needs to be changed in Cyclos to the deployment list. Make the change to the deployment list part of your commit(s), together with possible changes in the PHP code. The deployment list is stored in the git repo, in `cyclos_configuration\DEPLOYMENT.md`.
* If the deployment list does not contain any other tasks yet for the next release, start with a new heading at the top of the list, called 'Deployment Tasks for next release'.

## Testing
In GitHub any issue with the label 'resolved' is ready for testing. This does not mean it is also on the testenvironment yet. At the moment we do not use a convention for deploying things to the testenvironment. Maybe in the future we could create a small textfile on the testenvironment, containing just the date of the last time code was deployed to test.

If you would like to test a resolved issue that has not been deployed to test yet, you could do a git pull to your local environment and test the develop branch there. Maybe it is usually better to test things on the testenvironment, because this resembles the production environment more closely (for example being Linux instead of Windows). Also note that your local environment is only about the PHP part of things, using the testenvironment of Cyclos (presuming you do not have a complete running Cyclos environment locally).

To find [issues that may be ready for testing](https://github.com/circuitnederland/registrationform/issues?q=is%3Aissue+-label%3Atested+label%3Aresolved+is%3Aopen), filter the issues list with "is:issue -label:tested label:resolved is:open".

When you have tested an issue and find it it is solved, you can confirm the issue is indeed solved by adding the label 'tested' to the issue on GitHub. If you find the issue is not solved, create a comment on the GitHub issue describing your findings. [*Note: should we assign issues to people? Or do you receive an e-mail anyway if a comment is added to an issue you have worked on?*]

## Deployment
Once all 'resolved' isues in GitHub are labeled 'tested', a new release can be created and deployed to the production environment[*]. The procedure to do this consists of several steps:
1. Merge the develop branch into the master branch:
* In the develop branch in GitHub click the 'Pull Request' link or the 'New pull request' button . Fill in a title like 'Develop v1.1 release' and a body like 'For an overview of what is changed, see the commit list.'. Then, click 'Create Pull Request'.
* Accept the PR in the master branch in GitHub by clicking 'Merge pull request'. Leave the title to something like 'Merge pull request #123 from circuitnederland/develop' and the description to whatever you filled in in the previous step, for example 'Develop v1.1 release' and click 'Confirm merge'.
* Close any issues that are labeled 'resolved' but were not closed automatically by the previous step (commits that have 'Fixes #123' in their commit message will automatically close the corresponding issue as soon as the commit is merged into the master branch).
2. Decide the version number of the release, of the format 'x.y.z'. If it is a normal release, increase the minor number (for example increase 1.3.x to 1.4.0). If it is a major release, increase the major number (for example 1.3.x to 2.0.0). If it is a patch, it is probably a hotfix, not coming from the develop branch, but committed directly in master.
3. Switch to the master branch. For example in VSCode click the branch name in the bottom left and choose to checkout 'master'. Next, click the Synchronize button next to the branch name (which would now be 'master').
4. Describe the changes of this release in the CHANGELOG.md.
5. Check the deployment list. If the deployment list contains 'Deployment Tasks for next release', change that section to 'Deployment Tasks for release x.y.z'.
6. Commit and push the changes to the CHANGELOG.md and optionally the deployment list to the master branch, using a commit message saying 'Prepare release vx.y.z'.
6. In GitHub go to the release tab and click 'Draft a new release'. In the box 'tag version (Choose an existing tag, or create a new tag on publish)' fill in: vx.y.z. Leave the target on 'master'. Leave the title empty, fill in the description with something like 'Release x.y.z' and click 'Publish release'.
7. Manually transfer the PHP files to the production environment.
8. Manually apply all changes listed in the deployment list for this release in the production environment of Cyclos and copy-paste all changed file contents in the cyclos_configuration/scripts/ directory into the correct scripts or parameter sections in Cyclos.
9. Merge the changes of the master branch into the develop branch:
* First switch back to the develop branch, for example in VSCode click the branch name in the bottom left and choose to checkout 'develop'. Then click the Synchronize button next to the branch name (which would now be 'develop').
* Now merge the commits from master into develop making sure not to create a merge commit. Do this by executing a command (in VSCode the terminal window is opened with ctrl-j):
`$ git merge --ff-only master`
* Next, click Synchronize to push the changes to the develop branch on the GitHub remote.

[*] There may still be open issues before deploying a new release to production. There should not be resolved issues that have not been tested.