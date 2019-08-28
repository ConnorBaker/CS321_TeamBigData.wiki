# About

Our Trello board is the heart of our planned collaborative efforts. Trello serves as our Kanban board and our backlog and allows us to see the progress of tasks within a sprint at a glance.

Our Trello board is not 100% a Kanban board. This is due to the way it's been set up: our board is created at the beginning of a sprint and frozen at the end. Kanban is used to represent an ongoing process without deadlines or breakpoints.

Truthfully, what we have is a hybrid blend of a Kanban and Scrum boards.

# Format

![Our Iteration 1, Sprint 1 Trello Board.](https://github.com/ConnorBaker/CS321_TeamBigData/blob/master/images/TrelloBoard.png)

## States

### Planned

Notes in Planned are to be completed during the current sprint.

### Blocked

Notes in Blocked are unable to progress along the swim lane until some number of other notes are completed.

### In Progress

Notes in In Progress are currently being worked on.

### Staging

Notes in Staging are feature complete but being further tested against acceptance criteria (like regression testing, passing additional test cases, etc.).

### Done

Notes in Done are complete and have met their acceptance criteria.

### Backlog

Notes in the Backlog are to be completed during a different sprint.

## Content

The format for every note in the Trello board should be as follows.

### Title

The note should have a meaningful title.

### Labels

The note should have correct labels applied.

### Description

The note should have a detailed description of the task.

The note should have a list of users to which it is assigned.

### Blockers

The note should have a list of notes which are blocking it.

### Acceptance Criteria

The note should have a list of tasks to be met to be considered completed.

## Labels

![Some sample labels.](https://github.com/ConnorBaker/CS321_TeamBigData/blob/master/images/TrelloBoardLabels.png)

We use a variety of labels to better categorize notes that must be completed.

### User Story

This label is applied to notes which provide value directly to the customer. Typically (but not always) these will be things that face the customer, like Kibana visualizations.

See [Story](https://www.scaledagileframework.com/story/) for more information.

### Task

This label is applied to notes which provide value to the developer team. This label is typically reserved for updates or refactoring.

Tasks can be related to [Nonfunctional Requirements](https://www.scaledagileframework.com/nonfunctional-requirements/) in that they change the system requirements.

### Blocked

This label is applied to notes which cannot progress farther along the swim lane because another note is not completed.

### Blocker

This label is applied to notes which are preventing the progression of other notes.

### Feature

This label is applied to notes which have a complex task associated with them which can be further broken down.

Features are typically generated through interfacing with the customer. Once the teams have the features in the backlog they are broken down into user stories and tasks.

See [Features and Capabilities](https://www.scaledagileframework.com/features-and-capabilities/) for more information.

### Enabler

This label is applied to notes which provide value by providing for future expansion or improvement of a system. For example, an enabler may be a research spike.

See [Enablers](https://www.scaledagileframework.com/enablers/) for more information.

### Elasticsearch

This label is applied to notes related to Elasticsearch.

### NiFi

This label is applied to notes related to NiFi.

### Kibana

This label is applied to notes related to NiFi.

# Additional Resources

You can learn more about Kanban and Scrum boards via the following:

* [What is a kanban board?](https://www.atlassian.com/agile/kanban/boards)
* [Team Kanban](https://www.scaledagileframework.com/team-kanban/)