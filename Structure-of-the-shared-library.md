## Structure of this shared library
The most important part of the shared library is in the **com.redhat.devtools.intellij.commonUiTestLibrary** package.


### Package fixtures

### Package utils

### Class UITestRunner
* Class containing static methods for starting and closing IntelliJ for UI tests
* Class containing public enum IdeaVersion defining supported IntelliJ IDEA versions
* Class containing other public methods to work with the IntelliJ
   * getIdeaVersion()
   * getRemoteRobot()
   * getRemoteRobotConnection()


### JUnit UI tests to test this shared library
All the tools (both fixtures and utils) included in this project are covert by JUnit 5 tests. Those tests are included into github actions and started with every created pull request.
