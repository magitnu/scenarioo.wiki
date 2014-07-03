[![](https://cloud.githubusercontent.com/assets/5416988/3470916/a2e181bc-02be-11e4-99af-aaa42c222128.jpg)](https://cloud.githubusercontent.com/assets/5416988/3470838/f6fab378-02bd-11e4-8405-06d4d89c90a3.jpg)

The figure above illustrates an example of a documentation. It is represented by a hierarchical file and directory structure. Names and content can differ and depends on your naming in your documentation.

There can be several branch and build directories - it is determined by your source and version control. Each of them contains XML file with more details about it like version no., name, date, etc.

Use case, scenario and steps are scenarioo terminologies and holds all artifacts in the matter of documentation (i.e. text and screenshots). What exactly is an use case, scenario or a step? Let's explain by a more technical view. Use cases can be a test class of your UI tests and embraces scenarios (1:N). Scenarios describes an use case with more details how a number of test methods or more general UI-tests. Each UI-tests produces screenshots and steps triggered by events during run-time (e.g. a click-event in browser). Several documentation artifacts like web-page title, html-code or test status contained therein.

Finally the scenarioo server imports all these pieces and make them browseable in a comfortable way through the web client.

 
