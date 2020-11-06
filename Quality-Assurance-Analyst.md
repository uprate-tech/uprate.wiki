# Index

- [Procedures](https://github.com/uprate-tech/uprate/wiki/Quality-Assurance-Analyst#procedures)
  - [Logging a Bug](https://github.com/uprate-tech/uprate/wiki/Quality-Assurance-Analyst#logging-a-bug)
  - [Writing a Test Case](https://github.com/uprate-tech/uprate/wiki/Quality-Assurance-Analyst#writing-a-test-case)
  - [Acceptance Testing](https://github.com/uprate-tech/uprate/wiki/Quality-Assurance-Analyst#acceptance-testing)
  - [End-to-End Testing](https://github.com/uprate-tech/uprate/wiki/Quality-Assurance-Analyst#end-to-end-testing)
- [Methodologies](https://github.com/uprate-tech/uprate/wiki/Quality-Assurance-Analyst#methodologies)
  - [Zero Bug Policy](https://github.com/uprate-tech/uprate/wiki/Quality-Assurance-Analyst#zero-bug-policies)
  - [Pre Go-Live Testing](https://github.com/uprate-tech/uprate/wiki/Quality-Assurance-Analyst#pre-go-live-testing)

## Procedures

### Logging a Bug
- [ ] Open Pivotal Tracker project backlog view.
- [ ] Create a new story of type `bug` directly in the backlog [ [Zero Bug Policy]() ].
- [ ] Write the problem statement as the title of the story: `Spelling error on website 404 page`.
- [ ] Click the **Description** section to start editing the story description.
- [ ] Select the `Bug Report` option from the templates list.
- [ ] Fill in the `Steps to reproduce` the bug:
```
### Steps to reproduce
1. Log into the admin or employer portal
2. Open a url that does not exist
  - https://www.uprate.co.za/not-exists
```
- [ ] Fill in the `Expected` behaviour: _[ if you are unsure then chat to project manager about it ]_
```
### Expected
To see text `Page Not Found`.
```
- [ ] Fill in the `Actual` behaviour:
```
### Actual
Seeing incorrectly spelled text `Page Not Fond.`
```
- [ ] Add a video/screenshot of the issue in story comments, if not possible then write a comment to explain why.
- [ ] Add relevant labels for affected areas:
```
website,404 page
```
- [ ] Move the story down to the bottom of the current backlog.

### Writing a Test Case
_coming soon_

### Acceptance Testing
_coming soon_

### End-to-End Testing
_coming soon_

## Methodologies

### Zero Bug Policy
_coming soon_

### Pre Go-Live Testing
When going live with a new system for the first time, it is important to prioritise the types of issues to maximise system testing exposure to ensure that you can test all aspects of the system and log all bugs in one go. Remember junior software engineers can be very silly when it comes to the prioritisation of tasks.

#### 1. Workflow
It is most important that you can get to every nook and cranny of a system to ensure that you can test the entire system. Every process doesn't need to work 100% correctly at this point but you should be able to get to every process for testing. As an example:
It doesn't matter that contact us function is not working yet, when you can't log into the system.

**Rule:** A to Z must flow all the way but doesn't need to be 100% correct yet.
- On Pivotal Tracker, add `workflow` label to story and push story to the top of backlog.

#### 2. Process Flow
Having user-friendly features is important but not if the feature is not functioning correctly. As an example:
It doesn't matter that contact us feature is easily understandable, if you can't use it to contact someone.

**Rule:** A to Z must be 100% fully functional but not necessarily user-friendly [ [deep breathes](https://www.health.harvard.edu/staying-healthy/take-a-deep-breath) ]
- On Pivotal Tracker, add `process flow` label to story and prioritise just below `workflow` stories.

#### 3. Product
Making things look good is important but not if the feature is not understandable and usable by the customer at all. As an example:
It doesn't matter that contact us screen looks amazing, if the user has no idea how to use the feature.

**Rule:** A to Z must be 100% function and user-friendly but it is okay that it doesn't look exactly like the original design
- On Pivotal Tracker, add `product` label to story and prioritise just below `process flow` stories.

#### 4. Aesthetics
A sexy looking product will not only be good for customers but will also put the stakeholders at ease. So it is important not to deviate from original design, without good reason and fist consulting the stakeholders about it.

**Rule:** A to Z must be 100% function, user-friendly and closely resemble the original design.
- It is not always about looking good, it is also about the image or brand that the stakeholders are going for. I personally have deviated from original designs before, to make things look amazing, not realising that the stakeholders where not targeting the upper-class but where targeting the lower-class. And though my new design looked amazing it could potentially drive away their customers, as the customer may think that the product is for "rich people". I had to redo the entire product to match their original design which looked "cheap", but now I realise it was the whole point of the original design to look "cheap". So be careful of deviating from the original design.