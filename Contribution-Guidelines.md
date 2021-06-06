**Table of Contents**
> - [Coding Conventions](#coding-conventions)
>   - [Naming](#naming)
> - [Github Guidelines](#github-guidelines)
>    - [Branching](#branching)
>    - [Committing](#committing)
>    - [Pull Requests](#pull-requests)
>    - [Merging](#merging)

# Coding Conventions

## Naming

# Github Guidelines

## Branching
- Follow [Git Flow](https://guides.github.com/introduction/flow/) best practices
- Create your own branch to track changes
- If taking on a large feature, consider working off of a feature branch
- Pull in main branch before creating Pull Request to main

## Committing
- Create helpful, succinct commit messages
- Branch commits don't need to worry about breaking the build but any merge commit to main should compile and run without issue

## Pull Requests
- All discussion must be marked resolved before merge can happen
- Include as much context about the change in the PR description as possible but keep it succinct.

## Merging
- When merging to main, use squash commit
- Author is in charge of merging their work after it has been reviewed
- Policy has been set to auto-delete merged branches from remote but these can be restored or still accessed locally if needed.