## Index

- [Procedures](https://github.com/uprate-tech/uprate/wiki/Software-Engineer#procedures)
  - [Hotfixing a Bug](https://github.com/uprate-tech/uprate/wiki/Software-Engineer#hotfixing-a-bug)
  - [Fixing a Bug](https://github.com/uprate-tech/uprate/wiki/Software-Engineer#fixing-a-bug)
  - [Building a Feature](https://github.com/uprate-tech/uprate/wiki/Software-Engineer#building-a-feature)
- [Methodologies](https://github.com/uprate-tech/uprate/wiki/Software-Engineer#methodologies)
  - [Quick Wins](https://github.com/uprate-tech/uprate/wiki/Software-Engineer#quick-wins)

## Procedures

### Hotfixing a Bug
_coming soon_

### Fixing a Bug
- [ ] Open Pivotal Tracker project backlog.
- [ ] Find the first non-blocked, unstarted and most relevant bug from the top [ [Quick Wins]() ].
- [ ] Start the story so that nobody else grabs it.
- [ ] Review the story:
  - [ ] Does description contain a clear problem statement?
  - [ ] Does description contain clear steps to reproduce?
  - [ ] Does description contain a clear solution?
  - [ ] Are there relevant labels for affected areas?
  - [ ] Are there any videos or at least a screenshot in the story comments?
  - [ ] If no to any of the above:
    - [ ] Create a chore: `Refine steps to reproduce, actual and expected sections for #175037991`.
    - [ ] Assign the chore to the project manager.
    - [ ] Assign the chore as a blocker for this story and write a comment to explain why it is blocked.
    - [ ] Mark the story as unstarted.
    - [ ] **Pick up a new story.**
- [ ] Ensure that you are on the `dev` branch for your local environment.
- [ ] Try to reproduce the issue on your local environment.
- [ ] If you have not been able to reproduce the issue within 2 hours of picking up the story, then:
  - [ ] Ask a senior software engineer for guidance
  - [ ] If you have still not been able to reproduce the issue within 3 hours of picking up the story, then:
    - [ ] Create a chore to ask for more information regarding the reproduction steps: `More context required`
    - [ ] Assign the chore to the project manager.
    - [ ] Assign the chore as a blocker for the bug and write a comment of `can't replicate, more context required`.
    - [ ] **Pick up a new story.**
- [ ] Once you have reproduced the issue you need to investigate and understand it:
  - [ ] Check your web browser network and console output for errors.
  - [ ] Check the logs for more context.
  - [ ] Set some breakpoints and step through the code routines.
  - [ ] If you have spent more than `story points x 4 hours` of effort from picking up the story, then:
    - [ ] Write a comment on the story to explain what you have done so far and where you are stuck.
    - [ ] Assign the `Senior Required` review to the story.
    - [ ] Set the story status to `Unstarted`.
    - [ ] **Pick up a new story.**
- [ ] Once you have found the problem area in the code:
  - [ ] Add code required to fix the issue.
  - [ ] Prefix your git commit messages with the story id: `#175037991 fixed spelling error on page 404`.
- [ ] Try to reproduce the issue on your local environment:
  - [ ] If you are able to reproduce the issue on your local environment:
    - [ ] Write a comment on the story to explain what you have done so far and where you are stuck.
    - [ ] Assign the `Senior Required` review to the story.
    - [ ] Set the story status to `Unstarted`.
    - [ ] **Pick up a new story.**
- [ ] Ensure that all your code changes have been committed and pushed to the relevant git repo(s).
- [ ] **Mark story as finished.**

### Building a Feature
_coming soon_

## Methodologies

### Quick Wins
_coming soon_