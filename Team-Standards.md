When contributing to this repository, make sure that you follow the processes below.

# Issues

1. Issue title starts with a capital letter and ends without punctuation.
1. Title must be brief, clear and relevant to its internals.
1. Use simple present tense if there is a verb.
1. Your issue body must follow the structure provided in the issue template.

**Examples issue titles:**

✗ ~~**Updating the use case diagram**~~
✓ **Update the use case diagram**

✗ ~~**Adding Login Endpoint For The Backend**~~
✓ **Add login endpoint for the backend**

# Commits

1. Make sure you don't change a lot of things in one commmit. It is hard for your team members to review them.
1. If the commit is about adding a button to frontend, do not change a lot of files in order to correct indentations or whitespaces. Writing clean code is also important but you should do it in another commit, not in a commit for adding button.
1. Make sure your commit name is relevant to what you have changed.
1. Commit summaries must be in lowercase.
1. If there is a verb in your commit summary, place them in the beginning of the sentence and use simple present tense.
1. Don't forget to include commit details if necessary. Sentences in commit details must begin with a capital letter and end with a punctuation.

**Example commit summaries:**

✗ ~~Add login button~~
✓ add login button

✗ ~~deleting unnecessary lines~~
✓ delete unnecessary lines

✗ ~~Files are updated.~~
✓ update files

**Example commit descriptions:**

✗ ~~button in the login page is centered. equipment details are added to the portfolio page~~
✓ Button in the login page is centered. Equipment details are added to the portfolio page.

# Branches

| Branch Name 	| What for 	| Description 	| Example 	|
|-------------------------	|-----------	|---------------------------------------------------------------------	|------------	|
| master 	| Development 	| Used for development, accepts merges from feature or hotfix branches. 	| - 	|
| stable 	| Stable 	| Is stable, accepts merges from master or hotfix branches. 	| - 	|
| feature-{f&#124;b&#124;m}{no} 	| Feature 	| For new features, must be checked out from master. 	| feature-b121 	|
| hotfix-{f&#124;b&#124;m}{no} 	| Hotfix 	| For fixing release bugs, must be checked out from stable. 	| hotfix-m163 	|

1. ```master``` branch is used for development. It accepts merges only from ```feature``` or ```hotfix``` branches.
1. ```stable``` branch is composed of commits that are merged from ```master``` and are tested/stable. It can also accept merges from ```hotfix``` branches to fix bugs.
1. ```feature``` branches stem from ```master```. These branches correspond to a new feature issue (e.g. branch ```feature-f123``` is created for a frontend feature issue with id 123). These branches must be deleted after merging.
1. ```hotfix``` branches stem from ```stable```. These branches correspond to a bug issue (e.g. branch ```hotfix-m142``` is created for a mobile bug issue with id 142). These branches must be deleted after merging.

<p align="center">
<img src="https://github.com/bounswe/bounswe2019group8/blob/master/images/git-workflow.png" width=600>
</p>

# Pull Requests

1. PR title convention is same with the issue title convention.
1. It is OK to make PR title equal to the corresponding issue's title.
1. Every team member working in the same sub-team (e.g. everyone in the backend) must review the pull request and approve it in order for the PR to be merged.
1. If a member gives a feedback to change something in the code, the changes must be made and make that person approve the new changes. If everyone approves, then the PR can be merged.
1. Your PR structure must follow the guidelines provided in the pull request template.

**Example PR titles:**

✗ ~~**changing logo in mobile app.**~~
✓ **Change logo in mobile app**

✗ ~~**deploying the backend application**~~
✓ **Deploy the backend application**
