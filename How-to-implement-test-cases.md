### How to implement test cases
Tasty restricts a test case to be described in a predefined way via inheritance.

To implement a test case group, one should inherit one of the four **Tests** classes:
* **Tests**
* **UnitTests**
* **SubjectBasedTests**
* **WebsiteIntegrationTests**

Classes listed above provides functionalities to facilitate test implementation and will be introduced below.
***
**Tests** class provides a simple skeleton, and has its own state.

There are three states in a test case, namely, arrangement, executing, and validation.  
- First of all, data must be set up, or arranged, for the next executing operation.
- Next step is to execute the test statement and to store the results of execution.
- Finally, the results should be validated.

**Tests** defines those operations as methods which accept a delegate and, moreover, provides overridable initialization and cleanup methods for customization.

Example using MSTest:

    [TestClass]
    public class AdditionTests : Tests
    {
        [TestMethod]
        public void AdditionTest()
        {
            Arrange(() =>
                {
                    TestData.Of<int>("x").Value = 1;
                    TestData.Of<int>("y").Value = 2;
                });
            Test(() =>
                {
                    TestData.Of<int>("z").Value = TestData.Of<int>("x").Value + TestData.Of<int>("y").Value;
                });
            Validate(() =>
                {
                    Assert.AreEqual(3, TestData.Of<int>("z").Value);
                });
        }
    }