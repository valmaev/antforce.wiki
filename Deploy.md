#Deploy
##Description
Deploys code on Force.com organization with following options:

* run Apex unit tests with support of test class wildcards (via `batchTest` nested element)
* run Apex unit tests for specific test classes (via `runTest` nested element)
   * case with simultaneous usage of `batchTest` and `runTest` also supported
* generate reports in following formats
    * JUnit
    * Cobertura
    * HTML Coverage

It also provides integration with [TeamCity](https://www.jetbrains.com/teamcity) build server:

* task automatically detects that it executed during TeamCity build
* it provides statistics about tests and coverage via [Service Messages](https://confluence.jetbrains.com/display/TCD10/Build+Script+Interaction+with+TeamCity#BuildScriptInteractionwithTeamCity-servMsgsServiceMessages)

AntForce' Deploy task (see [DeployWithTestReports](https://github.com/valmaev/antforce/blob/master/src/main/kotlin/com/aquivalabs/force/ant/DeployWithTestReportsTask.kt) class) inherits from [Deploy task](https://developer.salesforce.com/docs/atlas.en-us.daas.meta/daas/forcemigrationtool_deploy.htm) that comes with Force.com Migration Tool. It means that **all the parameters and nested elements from DeployTask available to use** and have same meaning and behaviour (unless other specified).

##Parameters
|Attribute|Description|Type|Required|Default|
|---|---|---|---|---|
|`enforceCoverageForAllClasses`|When set to `true`, task will enforce precise code coverage calculation.|Boolean|no|false|

TODO: differences from Force.com Migration Tool for `testLevel`
##Nested elements
###batchTest
###junitReport
###coberturaReport
###htmlCoverageReport

##Examples
TODO:

* wildcards with/without runTest
* all reports
