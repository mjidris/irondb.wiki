_**Note:** This page is a work-in-progress._

This page provides the policies and guidelines that are to be implemented during development in this capstone project. 

## Branches
* The master branch should always have a working/stable copy of the project.
* The dev branch should also have a working copy of the project. It can “break” periodically as this is where the most up-to-date development is being done. 
* Team members must create one branch per user story. The branches name must be “US#” where # is the user story’s unique number. (eg. US78). (This is subject to further discussion)
* Team members are free to create sub-branches off of user story branches for different tasks. These should be named as “US#-Task#”. (eg. US63-Task15)
* Branch names can also include a small description of the feature being developed. (eg. US15-update-documentation)
* Branches should be deleted after being merged into develop.

## Commits
* Team members should write good commit messages. Namely each commit should include the following:
    * The US# and Task# associated with the commit.
    * A short descriptive title.
    * A clear and concise message explaining what changed and why it was changed.
* Read the following resource for more information on good commit messages: https://chris.beams.io/posts/git-commit/

## Merging
* Before merging to master do a Pull Request.
* Pull Requests to dev and master branch should always be fast-forwards.
Pull Requests
* At least one team member should approve a Pull Request (review it).
* ONLY ONE Team member (Git master) is allowed to do the merge into master (different person for each Sprint) - choose the responsible person at the end of week 1 and tell me who it is! In case that person is not available for some reason, someone else is allowed to do it, but please provide a comment in the Pull Request for it.
* IMPORTANT: the Git master from above is NOT responsible for doing all code reviews and resolving conflicts. (resolving conflicts should be done by the individual creating the Pull Request – see workflow below). The Git master is the one who should make sure that all Pull Requests are fast forwards and that all Pull Requests are approved by someone. Thus, talking to the team and making sure Pull Requests are done correctly. Then the Git master should only push the "merge" button on GitHub.

## Advised Workflow
* Branch from dev into your US# branch (this branch should always have a working version).
* Work on your new US branch and optionally branch into a US#-Task# branch.
* Each commit message needs to state the US and task and describe what you did. Check what a good commit message entails and how to group your commits.
* Commit small changes, even if they do not compile yet (you are in a US/task branch so it is ok). The instructor wants to see that we commit frequently/consistently.
* Push to the remote repo often.
* When User Story is done, merge current dev into your US branch.
* Test if everything works after dev was merged into your US branch (you should test thoroughly).
* If everything worked well, create a Pull Request to dev and request a review from someone to double check.
* Reviews of Pull Requests should include good comments. Be specific!
* Good teams usually merge dev into the US branches as soon as dev changed. Communicate this to everyone so they can merge the new dev into their US branch, eg. write a short Slack message that everyone should pull and merge dev into their US branches.
* If the dev is in good shape, create a Pull Request to master (this should be a fast forward and the dev should be thoroughly tested).
* Team members should review and write comments on the Request.
* One designated team member then merges the Pull Request into the master branch (this is done to have another level of security).
* Merging into master should always be a fast forward (as should into dev). The complicated merges should all be resolved on User Story branches.

## BLACKBOX UNIT TESTS
Modified from Unittest-project-1.pdf in Week 2 module
* Identify areas of code to unit test and implement unit tests in your project.
* Tests can be added before or after implementation.
* Individuals must write unit tests in each sprint (at least 4 per team member per Sprint).
* In your commit message state clearly that this is a Unit tests commit.
* You can:
    * Write unit test for your own code.
    * Write unit test for code of a team member for quality purposes (remember often it makes sense if somebody other than the developer implements tests)
    * Write unit testes for the given code base in parts you seem fit.
Adding Tests
* Add a test folder to Memoranda which includes all your tests and thus can be run easily. Add it to src.test.java.

## REVIEWS
* Reviews should be done by one or more team members (non necessarily the git master). The Git Master is not the one having to do all reviews.
* Preferably you should already do Code Reviews before merging into your Dev branch. You should write your comments for your Code review into the Pull Request you are reviewing.
* Pull Request to be reviewed by at least one team member (write detailed code reviews not just "good code").
* Each team member must do at least 2 Code reviews in Sprint 2 and 4 in Sprint 3. Depending on when you review that you might need to do more or less (eg. more code in each Pull Request then more work for each PR, or many Pull Requests less work for each PR but many to review).
* Even documentation changes should be reviewed.
* Code going into Master should be looked at by at least two team members (approved by 2 team members for Pull Request).
