This page is about how to behave and which rules to follow when developing for Scenarioo.

All Scenarioo developers should carefully read this and follow this rules when working on Scenarioo.

1. **Work on Backlog items:**
   * Consider our product backlog containing user stories as "issues" and help keeping it up to date: see https://github.com/scenarioo/scenarioo/issues
   * The backlog is structured in a Kanban-like manner with different milestones: Backlog (Prio1/2/3), Planned, In Progress. Please make sure that you never have more than 2 issues in the "In Progress"-milestone assigned to you and never more than 3 in the "Planned"-milestone.
   * Before you start working on something make sure there is an issue opened for that in the backlog. If not yet present, then open one!
   * If you plan to work on an issue soon, then assign it to the "Planned" milestone and to yourself (but never more than 3 issues at once!).
   * Before you start working on an issue, assign it to the milestone "In Progress" and to yourself (never more than 2 issues at once!).
   * When working on a issue for longer please place a comment on the issue telling the others what exactly you are currently working on or what the progress is. This is important to keep your colleagues updated about what you are working on and to avoid redundancies in work between developers and even provide possibility for collaboration (helping each other).
   * Also place a short comment when you finished working on something for an issue or you are stuck etc., such that other know they could continue your work (in case the issue is not yet finished).
   * Close issues, when you think that an issue is finished. If possible let it review by a colleague (ask them to review by putting a comment on the issue and assign it, the reviewer will then close the issue after the review)

2. **Coding Guidelines**: your code has to fulfill the Scenarioo Coding Guidelines before pushing to the repository: see [Coding-Guidelines](Coding-Guidelines)!

3. **Passing Unit Tests**: Do not push code to the repository before all unit tests are green: all Javascript and all Java Unit Tests!

4. **Commit comments:**
   * Place the number of the issue in your commit comments (like this: #nn) followed by the issue title and a short description what you exactly did. This helps to keep track and document what has been done for an issue. See following example for a proper commit comment for an example issue with number 88 and title "improve build import process":

> ` #88 improve build import process` \   
> ` put some more details about your checkin on following lines ...`

5. **CI Build green:** Check that the continuous integration build passes successfully after you push your changes to the git repository (otherwise fix it!): https://forkch.dyndns.org/jenkins/job/scenarioo/





