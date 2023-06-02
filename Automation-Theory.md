# Write the smallest number of tests possible to reach the required level of quality or confidence in the system being developed.
# Characteristics of Good Automated Tests
* Isolated (no side effects on other tests)
* Independent (can be run in any order)
* Repeatable (always pass or fail)
* Maintainable (easy to change)
* Valuable
#  Types of Automation testing
## Unit test
* Low level
* Highly focused
* Quick to execute
* Easy to test all parts/paths of code
## Integration tests
* Higher level than unit
* Things working together
* May be slow if external dependencies involved
* Harder to test all parts/paths of code
## Subcutaneous test
* Just below the surface of the UI
* Can test all the non-UI components working together
* Potentially quicker than automated UI tests
* Difficult to test UI
* Doesn't test logic coded into the UI
## Functional User Interface tests
* Testing as if we are end-user
* Manipulating UI elements
* "Full stack" testing
* Not testing look and feel
* Slow to execute
* Potentially brittle
# Data-driven testing can be combined with any type of automated test
# Business-readable tests help ensure that the right thing is being built and that it's being built right
## Gherkin
Gherkin is a business-readble DSL (Domain Specific Language) that describes the software's behavior without going into details about how the behavior is implemented. It allows you to document the system using non-technical language and also create automated tests from non-technical descriptions.