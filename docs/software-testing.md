# Software Testing


## Software Testing
Software testing is a process used to ensure that the source code you write does what it's supposed to do. This process helps you find errors.


## Testing Strategies

### White-Box Testing
Focuses on **implementation** with internal knowledge of design, algorithms, and constraints. Emphasizes code coverage.

| Type | Description |
|------|-------------|
| **Unit Testing** | Tests a small part of a service (e.g., a class). Should be fast, understandable, automatic, and isolated from external resources. |
| ↳ *Solitary Unit Test* | Tests a class in isolation using mock objects for its dependencies |
| ↳ *Sociable Unit Test* | Tests a class and its dependencies |
| **Integration Testing** | Tests software modules to verify overall functionality. Requires knowledge of implementation internals. |

### Black-Box Testing
Focuses on **software features** without relying on internal knowledge of the implementation.

| Type | Description |
|------|-------------|
| **Functional Testing** | Verifies that input is accepted and expected output is produced without errors |
| **System Testing** | Tests all parts of an application |
| **Acceptance Testing** | Verifies the application meets customer-specified requirements |
| **Performance Testing** | Checks whether the system meets performance requirements |


## Test Case
A test case is a set of test inputs, execution conditions, and expected results developed for a particular objective — such as to exercise a particular program path or to verify compliance with a specific requirement.


## Test Doubles
A **test double** is an object that simulates the behavior of a dependency.

| Type | Description |
|------|-------------|
| **Stub** | A test double that returns values to the System Under Test (SUT) |
| **Mock** | A test double that verifies the SUT correctly invokes a dependency. Often also a stub. |

!!! note
    The terms *stub* and *mock* are often used interchangeably, but have slightly different behavior.


## Test-Driven Development (TDD)
TDD is a software development process based on short iteration cycles and unit tests.

**Process:**

1. Write an automated test
2. Ensure the test **fails**
3. Write the code
4. Ensure the test **passes**

**Benefits:** Drives the API and design, provides good code coverage, promotes safe code refactoring, and keeps developers focused on the task.
