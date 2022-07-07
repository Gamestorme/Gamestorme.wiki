# Welcome to the Gamestorme wiki!

Before continuing with your integrations and deployments, please read this wiki to ensure you have the understanding to how the entire project runs.  If you have any questions, please feel free to ask.

This project is for the creation, maintaining the Gamestorme.com website. If the project contains any _Remote Project_, it will be on a separate repository. Make sure that the code changes that are being pushed to this project only pertains to https://www.gamestorme.com project only.

_Remote Project_ = any project that is not the website, i.e. wallet, apps, web apps, etc. This document will be updated without warning, so please make sure to check it out constantly.

# GitHub Flow Branch Strategy

`master` - this branch is locked and cannot be used to merge your feature branch with your code changes into. This main branch will be used to deploy the project once ready for deployment.

`develop` - this branch is where you will create your feature branch in order to develop and create your code changes. Once you have this branch on your local This branch will be used to merge into main once code comply with code quality.

# Create a fork
First, fork the repository.

The repository has two main branches:

`master`, a stable branch mostly used for releases that receives changes only occasionally

`develop`, the branch where the active development takes place; receives changes frequently

Your work will be based off the `develop` branch.
***


To incorporate new commits from `develop` into your feature branch, use `git pull` or equivalent GUI action.  For more on `git`, make sure to go over [git's documentation](https://git-scm.com/doc). 

Make sure to create a branch like this `feature/name-of-your-feature`, and push directly to the repo (`develop` branch).

## Commit your changes
After a portion of feature you are working on is done, it's time to commit your changes!  Make sure that your changes reflect the requirements from this wiki and from the ticket from the _Projects_ page.

Each commit should be small, self-contained, and should solve only one problem at a time, unless instructed otherwise due to any broken issues, however, this is very unlikely.

Each commit name and message should be clear, concise, and informative: Please consider checking these resources: [writing a commit message](https://chris.beams.io/posts/git-commit/) and [writing a good commit message](https://dev.to/chrissiemhrk/git-commit-message-5e21)

## Create a pull request
When you are done, you will create a [pull request](https://github.com/gamestorme FIX) to request feedback from the rest of the community. At this point, your code will be automatically tested against our [code guidelines](https://github.com/gamestorme FIX)) (Spotless, SonarCloud, CodeQL, and more).

Each pull request should be clear, concise, and informative. Please consider checking these resources: [writing a great pull request](https://www.pullrequest.com/blog/writing-a-great-pull-request-description/) and [unwritten guide to pull requests](https://www.atlassian.com/blog/git/written-unwritten-guide-pull-requests).

A pull request should only implement one feature or bug-fix. If you want to add or fix more than one thing, please submit another pull request.

Please note that this wiki can and will change over time, therefore, make sure to check this out periodically as these changes may take effect without previous notice.
***