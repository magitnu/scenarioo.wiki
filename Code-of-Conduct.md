This page is about how to behave and which rules to follow when developing for Scenarioo.

All Scenarioo developers should carefully read this and follow this rules when working on Scenarioo.

1. **Work on Backlog items and commit comments:**
   * Consider our product backlog containing user stories as "issues" and help keeping it up to date: see https://github.com/scenarioo/scenarioo/issues
   * Before you start working on something make sure there is an issue opened for that in the backlog. If not yet present, then open one!
   * Before you start working on an issue, make sure to place a comment that you are starting to work on that, and what exactly you are going to do for that issue. This is important to keep your colleagues updated about what you are working on and to avoid redundancies in work between developers.
   * you should also assign an issue to you, when working on it (but this is not mandatory, in case that  several developers work on the same issue).
   * also place a short comment when you finished working on something for an issue or you are stuck etc., such that other know they could continue your work (in case the issue is not yet finished).
   * place the number of the issue in your commit comments (like this: #nn) followed by the issue title and a short description what you exactly did. This helps to keep track and document what has been done for an issue. See following example for a proper commit comment for an example issue with number 88 and title "improve build import process":
  #88 improve build import process
  put some more details about your checkin on following lines ...
   * close issues, when you think that an issue is finished. If possible let it review by a colleague (ask them to review by putting a comment on the issue and assign it, the reviewer will then close the issue after the review)

2. **Coding Guidelines**: your code has to fulfill the Scenarioo Coding Guidelines before pushing to the repository: see [Coding Guidelines](wiki/Coding-Guidelines)!

3. **Passing Unit Tests**: Do not push code to the repository before all unit tests are green: all Javascript and all Java Unit Tests!






