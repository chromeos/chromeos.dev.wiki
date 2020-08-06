## High-level guide to make changes

- Create a branch
- Make your changes in your branch
- Lint your files with prettier `npm run prettier`
- Commit your changes
- Push your changes
- Make a pull request from your branch

## Branch naming convention

Follow these conventions to name your branches.

- The `trunk` branch. The ultimate source of truth. All branches should derive from `trunk`.
- A `feature` branch. Use a `feature/<name>` branch when you want to work on a new feature for the site. `<name>` should be a short description of the feature.
- A `bug` branch. Use a `bug/<id>` branch when you want to work on a reported issue. `<id>` should be the GitHub issue id.
- A `hotfix` branch. Use a `hotfix/<name>` branch when you want to work on a critical issue. `<name>` should be a short description of the issue.

## Creating a pull request (PR)

General considerations.

- Before creating a PR, make sure the changes comply with the [QA](#qa) section.
- Use the PR description template configured for the project.
- Use branches out of the `trunk` branch to create PRs. Avoid using branches of other branches.
- Make sure to link the PR to the issues it solves. [GitHub provides many options](https://help.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue). Favor the use of the `resolves` keyword in the PR description that comes with the template.
- After the PR is approved and the branch merged, make sure to remove the branch from the repository. This can be done from the PR’s detail page.
- Use ZenHub to fill all the extra information. Check the [project management tools section](##project-management-tools) for instructions on how to integrate GitHub and ZendHub.
- Connect the PR with an existing issue. This one is different from the linked issues connected using the regular GitHub process.
- Include as much information as possible. i.e. Epics, Labels, Releases, Milestones, etc.

## Staging links

The project uses Netlify to automatically generate staging links. When a new PR is created a Netlify bot will start a parallel process to spin up a staging link with the changes of the branch used to create the PR. Once the process is done, the Netlify bot will include a comment in the PR with a staging link.

**Note:** To make the review process easier edit your PR description with the staging url specifying the path of the page/component you are creating/updating.
