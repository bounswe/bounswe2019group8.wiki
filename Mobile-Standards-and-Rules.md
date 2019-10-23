When contributing to mobile branch and android application, make sure that you follow the processes below.

1. All functions should be private unless it is needed otherwise.
1. Code should not be written inside “on create” function except layout, api initilization and small code block.
1. Commit and push should be performed after checking the app is working on emu or phone.
1. Create first issue/s related to your work.
1. For feature create new branch called feature-m180 where 180 is the issue code as an example.
1. For bug related to your code, create new branch called bug-m180 after you open new issue related to this bug.
1. After you create new branch, create PR, add reviewers for other people in the group, not assign to anyone, add labels.
1. Do not merge your own PR. Only reviewers can close your PR.
1. If you want to use a string in your layout, make sure you initiliaze in strings class and use this key in your layout.
