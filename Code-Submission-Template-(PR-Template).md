## Code Submission Guidelines & Best Practices:
* For Work In Progress(WIP) Pull Requests, please use the Draft PR feature, see https://github.blog/2019-02-14-introducing-draft-pull-requests/ for further details.
* For a timely review/response, please avoid force-pushing additional commits if your PR already received reviews or comments. 
* It's a good practice to ammend the commit while pushing Feedback-fixes, `git commit --ammend`
* Before submitting a Pull Request, please ensure you've done the following:
  - Read the Coding Style Guide of your project: Coding Style Guide Link
  - Create small PRs. Address one thing in this PR.
  - Use descriptive branch names & commit messages.
  - Provide tests for your changes.
  - Update any related documentation and include any relevant screenshots.


# Template

## Description 
Describe the changes here. Please do not leave this blank.
_Ex: This PR [adds/removes/fixes/replaces] the [feature/bug/etc]_


## What type of PR is this? (check all applicable)

- [ ] Feature
- [ ] Bug Fix
- [ ] Documentation Update
- [ ] Style
- [ ] Code Refactor
- [ ] Performance Improvements
- [ ] Test
- [ ] Build
- [ ] CI
- [ ] Chore (Release)
- [ ] Revert


## Related Tickets & Documents
For pull requests that relate or close an issue, please include them.
Ex: Related Issue #435 or add link to ticket | Closes #1234 or add link to ticket

- Related Issue #
- Closes #

_Note: Know more [Github's guidance on linking issues to pull requests](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue).
For example having the text: "closes #1234" would connect the current pull
request to issue 1234.  And it will merge the pull request, Github will
automatically close the issue._


## Mobile & Desktop Screenshots/Recordings (if applicable)
Visual changes require screenshots


## Steps to QA

Please replace this line with instructions on how to test your changes, a note
on the devices and browsers this has been tested on, as well as any relevant
images for UI changes.

1. Click a link
2. Do this thing
3. Validate you see the thing working


## Added/updated tests?
_We encourage you to keep the code coverage percentage at 80% and above._

- [ ] Yes
- [ ] No, and this is why: _please replace this line with details on why tests
      have not been included_
- [ ] I need help with writing tests

## Added to documentation?

- [ ] README.md / Shared project docs / confluence page / storybook (As per your project needs)
- [ ] no documentation needed

## [optional] Are there any post-deployment tasks we need to perform?
