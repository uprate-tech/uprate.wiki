# Procedures

- Writing a Test Case
- Logging a Bug
- Acceptance Testing
- End-to-End Testing

## Logging a Bug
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

## Policies

- Zero Bug Policies