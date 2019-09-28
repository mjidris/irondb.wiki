This page provides the policies and guidelines that are to be implemented during development in this capstone project. 

## Branches
* The master branch should always have a working/stable copy of the project.
* The dev branch should also have a working copy of the project. It can “break” periodically as this is where the most up-to-date development is being done. 
* Team members must create one branch per user story. The branches name must be “US#” where # is the user story’s unique number. (eg. US78). _(This is subject to further discussion)
* Team members are free to create sub-branches off of user story branches for different tasks. These should be named as “US#-Task#”. (eg. US63-Task15) (Again, subject to further discussion)_
* Branch names can also include a small description of the feature being developed. (eg. US15-update-documentation)
* _(can consider adding a requirement to delete completed branches upon successfully merging. May not make 100% sense from a grading standpoint.)_

## Commits
* Team members should write good commit messages. Namely each commit should include the following:
    * The US# and Task# associated with the commit.
    * A short descriptive title.
    * A clear and concise message explaining **what** changed and **why** it was changed.
* Read the following resource for more information on good commit messages: https://chris.beams.io/posts/git-commit/
* In summary, anyone looking at a commit (team member, grader, sponsor) should be able to trace it back to a User Story, Task, or Requirement.

## Merging & Pull Requests
* All merges to the develop and master branch must be done via pull requests.
* Pull Requests to develop and master branch should always be fast-forwards. That is to say, there should never be any merge conflicts.
* All pull requests to develop and master must have at least two team members approving the merge. If two team members collaborated on the branch being merged, ideally two other members would be performing the review. 
* All merges to the master branch should be performed by the team member managing the github repository. In the event this person is unavailable to perform the merge, another team member can substitute, however, they must document this in the pull-request.
* Similar to commits, all pull-requests must document the following:
    * The US# and Task# (could be multiple) associated with the branch.
    * A short descriptive title.
    * Clear documentation on **what** is changing and **why** it is changing.
    * Any screenshots or additional documentation that would be helpful to team members reviewing.
    * Steps on how to test/verify the functionality being added.
* All team members are responsible for resolving their own merge conflicts. This is not the responsibility of team members conducting the code review or the github manager.
