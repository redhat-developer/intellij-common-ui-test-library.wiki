### Package fixtures
A fixture is a representation for a UI object (such as button, label, input field etc.). Using a fixture you are able to access IntelliJ IDEA UI and interact with it. There are several provided fixtures in the fixtures package.

### Package utils
This package contains several classes with methods and constants that are used by the library. You can find here utils for taking screenshots, transforming Remote-Robot labels into String or constants representing button labels.

### Class UITestRunner
* Class contains static methods for starting and closing IntelliJ IDEA for UI tests
* Class contains public enum IdeaVersion defining supported IntelliJ IDEA versions
* Class contains other public methods to work with the IntelliJ
   * getIdeaVersion()
   * getRemoteRobot()
   * getRemoteRobotConnection()

