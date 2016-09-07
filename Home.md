# Git(hub) Usage

## Git Guidelines

### Committing

Please *locally* commit your work often. Any state that you want to be able to get back to needs to be marked by a commit (more or less).

#### Commit Messages

Commit messages should be descriptive. The first line should be short and should fill in the blank in:
> "The contents of this commit ____"

E.g. "Add the schedule feature" instead of "This commit adds the schedule feature"

If you need to add more information to the commit message, leave a blank line after the first one and then add the extra information. This part of the message should be in complete sentences (or close enough).

### Branches

#### Branch naming

Feature branches should use the following naming convention: `feature/name-of-the-feature`. Try not to make branch names too long.

#### Branch creation

All feature branches should be branched off of develop. To create a branch off of develop:
    ```bash
    $ git checkout develop
    $ git branch feature/my-feature-branch
    ```
To switch to that branch:
    ```bash
    $ git checkout feature/my-feature-branch
    ```
To create a branch and switch to it:
    ```bash
    $ git checkout -b feature/my-feature-branch
    ```

## Issues

We will be using Github Issues to keep track of what needs to be done, etc. If you want to create an issue, go to the issues tab in the repo and create an issue. Please use appropriate tags to help triaging go more smoothly. When adding an issue outside of sprint planning it should always get at least the **backlog** label and one of **story** or **bug** depending on what it is. Please try to add at least one more label (if one is applicable) to help organize things. Don't worry about the milestone.

## Pull Requests

### Before you create a pull request

Once you have a feature branch that's ready to be merged into develop, you should make a pull request. First, make sure you have done the following:

1. ***Locally*** pulled `develop` and merged it **into** your feature branch

    ```bash
    $ git checkout develop
    $ git pull
    $ git checkout feature/my-feature-branch
    $ git merge develop
    ```

   * Note that there may be merge conflicts during this step. ***You must resolve these locally before pushing***. If you have no idea what I'm talking about, ask for help.

1. Pushed your feature branch onto the github repo

    ```bash
    $ git checkout feature/my-feature-branch
    $ git push -u origin feature/my-feature-branch
    ```

### Creating a pull request

Once you've completed both of these steps, visit the repo page on github. Github will prompt you to create a pull request, which you can do by clicking the **compare and pull request** button. This will bring you into the pull request screen. Here you can edit the pull request title and message. The title of your pull request should be specific but need not go into great detail; it should reference the issue number of the issue that it resolves. If you just finished implementing the schedule (issue #32), your title might be:
> Add schedule view (#32)

The pull request message should ***explain in detail what the contents of the pull request do***. This is where you want to say exactly what will happen if this pull request is merged, what features were implemented, what is still left to do, etc. ***NOTE:*** The first line of the message should be "Resolves #<issue number>". This will let github keep track of everywhere an issue is referenced and will be useful for book-keeping.

### Code reviewing a PR

After you create a pull request, it's time for code review. Ideally, someone will review your code within a day, if not, **tell someone**. During this phase, people will leave either line comments (on specific lines you changed) or general comments (on the PR as a whole). You should read these comments, make changes as necessary, and push your code again when it's ready. Don't hesitate to ask someone why they made a certain comment.

### Merging a pull request

After a few people have given you a thumbs up on it or a "LGTM", you should merge your pull request. Unless you know what you're doing, you should choose the **Merge and squash** option from the dropdown.

**IT IS YOUR RESPONSIBILITY TO MERGE YOUR OWN PULL REQUESTS**

Once your PR is merged, you'll want to delete the github branch for it to keep things tidy.