_Note: This workflow assumes that you have already cloned the repository onto your machine._

This repository is setup so that pull requests are REQUIRED before merging individual work into the main branch. Therefore the workflow will be:

1. Create a new branch on your local machine where you will do your task.
2. Commit your work anytime you have made progress.
3. When your task is complete, push your branch to GitHub.
4. Create a pull request.
5. Once someone has approved your pull request, merge the branch into main.

**Another key aspect of this workflow**, is that a GitHub action will run that checks whether your code allows the repository to get built (for deployment) and if all tests pass. If this GitHub action fails, you won't be able to merge your pull request until you have resolved this issue.