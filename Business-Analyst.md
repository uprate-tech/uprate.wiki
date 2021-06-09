# Index

- Procedures
  - Requirements Gathering
  - Drawing/altering a process flow
  - Planning
  - Write a spec document
  - Create a wireframe/mockup/sample-file

## Requirements Gathering

- [ ] When gathering information always ask the 5 Whys
```
Example of the 5 Whys

Q: Why? A: The battery is dead. (First why)
Q: Why? A: The alternator is not functioning. (Second why)
Q: Why? A: The alternator belt has broken. (Third why)
Q: Why? A: The alternator belt was well beyond its useful service life and not replaced. (Fourth why)
Q: Why? A: The vehicle was not maintained according to the recommended service schedule. (Fifth why, a root cause)
```
- [ ] 5 Whys gets to the bottom of a particular problem.

```
5 Whys helps people get to the bottom of their roadblocks, both in business and wider life. But it’s worth mentioning 
again, as this is the biggest pro that 5 Whys brings! No more staring at a screen for hours upon hours, wondering ‘why?’. 

No more having to put up with a problem or issue because you weren’t sure how to tackle it. 
The 5 Whys process helps you become a pro at uncovering – and then solving – problems.
```

## Planning

**Note:** Always include an ETA for feedback so that stakeholders are aware of how urgent things are. And also harass the stakeholders if they are not getting back to us. As they are often very busy and tend to forget about these things.

- [ ] If required: Informal chat with system architect and product owner regarding high-level understanding and requirements
- [ ] Send formal request for requirements via email
```
[ETA: {{short-date}}] RE: Requirements for `{{epic}}`

Hi everyone

Please send us your feedback by {{long-date}} in order to avoid potential project delays.

{{introduction}}

{{define what you want it to do, in bullet points}}
{{example of what we understand about it so far, in bullet points}}

[[if any 3rd parties are involved, like an integrated system]]
{{contact details for business and technical representatives}}
{{request permission to contact them directly or what is the protocol for contacting them indirectly}}

{{send us what you have so far}}

Kind regards
---
{{signature}}

Notes:
- Refer to `we` and `us` seldomly to `I` or `me`, it helps reduce your individual risk.
- Use `I` and `me` more in terms of relationship building instead of day-to-day planning and comms.
```
- [ ] [Requirements gathering]() + Draft specification document
```
Note: Google drive document

# Specification Document
## {{epic}}

### Overview
{{very briefly describe the epic and what it aims to achieve}}

### 3rd Parties

#### {{3rd party name}}

##### Business
Name: Jane Doe
Email: janed@3rdparty.com

##### Technical
Name: John Doe
Email: johnd@3rdparty.com

### Requirements
{{high-level bullet points of requirements}}

### Context

{{any extra context received in meetings, telephone talks and emails}}
```
- [ ] Draft workflow diagram(s)

*todo: add example picture of workflow diagram*

- [ ] Draft wireframe(s)

*todo: add example picture of wireframe*

- [ ] Send specification document, workflow diagram(s) and wireframe(s) to system architect for review and acceptance
```
[ETA: {{short-date}}] RE: Specifications for `{{epic}}`

Hi System Architect(s)

We are about to send our specification documentation for `{{epic}}` to the stakeholders for approval.
Please review it and send us your feedback, if any, by {{long-date}}.

Also send us the rough estimate of work hours needed to complete the given scope of work.

Kind regards
---
{{signature}}
```

- [ ] Send specification document, workflow diagram(s) and wireframe(s) to stakeholders for review and acceptance
```
[ETA: {{short-date}}] RE: Specifications for `{{epic}}`

Hi everyone

Please send us your approval or feedback by {{long-date}} in order to avoid potential project delays.

{{introduction}}

Kind regards
---
{{signature}}
```

- [ ] Send specification document, workflow diagram(s) and wireframe(s) to systems architect for review and capturing of tickets in Pivotal as well as a detailed amount of work hours needed to complete epic
- [ ] Request via email that the Project Manager push this epic into the project timelines (Project Manager will communicate this with the client)