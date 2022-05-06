# Branch Name Syntax
Branches must be named following a `prefix-feature_name` scheme in order to easily understand the intent of that particular branch.

## Prefixes
The prefixes for naming a branch are as follows:
- `feat-*` for when you are working on a feature to be added to the project.
- `import-*` for when you are to import assets to the project.
- `bugfix-*` for when you are to fix a bug that has been found in `main`.
- `merge-*` for when you are to merge separate branches that have not yet been merged with `main`.
- `documentation-*` for when you would write documentation either for the repository or the features themselves.

## Examples
- `feat-grappling_hook_controls`
- `import-grappling_hook_audio`
- `bugfix-grappling_hook_aim`
- `merge-grappling_controls_aim`
- `documentation-grappling_hook_setup`

# Merging to `main`
By default, commits cannot be pushed on the `main` branch in order to keep the code clean and ensure that it is as stable as possible. In order to bring changes to main, commits would have to be merged from [pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests). These commits are squashed before merging in order to condense all changes to one commit.

<br> ![](attachments/before-squash.png)
<br> ![](attachments/after-squash.png)

After merging the pull request, it is recommended to delete the branch from the repository to avoid clutter as the branch history will still be seen in the pull request.

# Submitting issues
1. In the project repository, select `Issues` from the top menu.
    ![](attachments/select-issues.gif)
2. Press `New Issue` and select a template. If none are applicable from the templates, select `Open a blank issue` instead.
    ![](attachments/select-template.gif)
3. Write the contents of your issue. You can choose to follow or not the given templates depending on your needs.
    ![](attachments/submit-issue.gif)
4. If applicable, add the issue to a project. This would automatically add the issue to the appropriate board.
    ![](attachments/add-project.gif)

## Templates
- Asset Import
  - Create a report for assets that are not yet imported to the game.
  - By default, the lead artist is assigned to these issues.
- Bug Report
  - Create a report for bugs found in the main branch.
  - By default, the lead programmer is assigned to these issues.
- Feature Request
  - Create a report for a feature not yet found in the main branch.
  - By default, the lead designer, programmer, and artist are assigned to these issues.
