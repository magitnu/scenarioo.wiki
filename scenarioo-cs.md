**scenarioo-cs is still beta. Work is in progress.**

The scenarioo C# API helps you to produce user scenario documentations for the scenarioo webapplication out of your UI tests.

The scenarioo-cs project (source code) is hosted here:
https://github.com/scenarioo/scenarioo-cs

### How to use scenarioo-cs

The C# API is quite similar to the Java API. It contains all functionality to store documentation from UI tests in order to enable the scenarioo server to import them. Some kind of logic, especially for reading documentation, is not implemented as soon as we did not need them. Getting familiar with scenarioo in your C# projects, you need to check-out the code from GitHub and build the solution. The resulting assembly (Scenarioo.dll) enables you to produce documentation by referencing them in your project.

The test class ScenarioDocuWriterAndReaderTest provides some helpful information's about the HOW documentation can be created.

{
code test public test blabla
}