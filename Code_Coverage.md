## Capturing Code Coverage data from Unit Tests

From the Tests folder:

`dotnet test --collect:"XPlat Code Coverage"`

The test run will create a new folder under Tests/TestResults, named with a GUID. You need this to generate the code coverage report.

## Generating a Code Coverage report

`reportgenerator "-reports:TestResults\<GUID from above>\coverage.cobertura.xml" "-targetdir:coveragereport" -reporttypes:Html`

Open the generated Index.htm in the Tests\coveragereport folder in your browser.
