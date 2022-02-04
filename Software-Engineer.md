## Index

- [Procedures](https://github.com/uprate-tech/uprate/wiki/Software-Engineer#procedures)
  - [Hotfixing a Bug](https://github.com/uprate-tech/uprate/wiki/Software-Engineer#hotfixing-a-bug)
  - [Fixing a Bug](https://github.com/uprate-tech/uprate/wiki/Software-Engineer#fixing-a-bug)
  - [Building a Feature](https://github.com/uprate-tech/uprate/wiki/Software-Engineer#building-a-feature)
  - Handling a chore
  - Deploying to QA
  - Deploying to PROD/DEMO/STAGING
- [Methodologies](https://github.com/uprate-tech/uprate/wiki/Software-Engineer#methodologies)
  - [Quick Wins](https://github.com/uprate-tech/uprate/wiki/Software-Engineer#quick-wins)

## Procedures

### Hotfixing a Bug
The definition of a hotfix is: "a small piece of code developed to correct a major software bug or fault and released as quickly as possible". We only do this when a critical production bug is found that needs to be fixed ASAP.

- pull latest `master` into `hotfix` branch
```
git checkout master
git pull
git checkout hotfix
git pull
git merge master
git push
```
- attempt to fix the issue on `hotfix` branch
- - if the fix is too risky notify the project manager immediately so that they may weigh up the risks vs the impact. Continue with fix while you wait for their feedback.
- merge `hotfix` branch into `qa` branch
- get testers to test the critical fix
- create pull request from `hotfix` branch into `master` branch
- get peers to code review the hotfix
- fix any feedback that peers may provide
- merge `hotfix` branch into `qa` branch
- get testers to retest if any changes have been made during peer review
- peers to accept and approve hotfix which will then automatically deploy to production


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
- [ ] Open Pivotal Tracker project backlog.
- [ ] Grab the top most feature that seems to be the lowest effort and breakage risk for the highest reward [ Quick Wins ].
- [ ] Start the feature so that nobody else grabs it.
- [ ] Review the feature:
  - [ ] Does description contain a clear requirements statement? [why]
  - [ ] Does description contain a clear exceptions statement? [what]
  - [ ] Does feature contain a clear sub-tasks to complete? [how]
  - [ ] Are there relevant labels for affected areas?
  - [ ] Are there any videos, sketches, wire-frames or prototypes in the feature comments?
  - [ ] If no to any of the above:
    - [ ] Create a chore: `Feature grooming required, ticket scope not clearly defined #175037991`.
    - [ ] Assign the chore to the project manager.
    - [ ] Assign the chore as a blocker for this feature and write a comment to explain why it is blocked.
    - [ ] Mark the feature as unstarted.
    - [ ] **Pick up a new feature.**
- [ ] Once you have a clear understanding of feature requires, expectations, architecture and scope:
  - [ ] Draft a mini action plan for how and when you will deliver the sub-tasks. *[ backwards compatibility and feature flags should be considered as well ]*
    - [ ] Ensure that you take into account backwards compatibility and feature flags, if at all possible
  - [ ] Time-box each sub-task in your action plan
  - [ ] Communicate this action plan, including time-boxes, to your team leader


## Methodologies

### Quick Wins
_coming soon_

### Scrum

https://www.youtube.com/watch?v=XU0llRltyFM

https://www.youtube.com/watch?v=xcC0LmkzG9g



### Daily

arrive:
- check email
- check board
- - assign bronze tickets to yourself
- report daily standup
- loop
- - start a bronze ticket
before lunch:

Bug
- has understandable description
- has logs
- has screenshot/video
- has repro steps
- while: can repro && time < 4hrs
- - attempt fix
- if time >= 4: mark ticket as silver
- else: mark ticket as resolved

Epic
- has diagram(s) [how to guide]
--- vertical swimlanes
--- grey: normal
--- green: add
--- red: remove
- has requirement
- has reason
- has solution

Feature
- has sample(s)/prototype(s)/wireframe(s) [how to guide]
- has input field definitions
- has validation rules
- has business rules
- has api calls
