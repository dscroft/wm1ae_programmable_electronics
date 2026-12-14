<!--
module_id: unit_testing_unity
author:   David Croft
email:    david.croft@warwick.ac.uk
version: 0.0.1
current_version_description: Initial version
module_type: standard
docs_version: 2.0.0
language: en
narrator: UK English Female
mode: Textbook
title: Unity unit testing
comment:  This module introduces the the concepts of unit testing in C/C++, and how to use the unity framework to create and run tests.
long_description: This module introduces the the concepts of unit testing in C/C++, and how to use the unity framework to create and run tests.
estimated_time_in_minutes: 120

@pre_reqs
Learners should be familiar with basic programming concepts and the C/C++ programming language, including header files and using functions. 
@end

@learning_objectives  
- Describe what unit testing is and why it is important in C/C++
- Identify the main components of a C/C++ unit test
- Understand how to use the unity framework to write and run tests
- Understand the steps of the Test Driven Development (TDD) cycle

@end

good_first_module: false
collection: demystifying
coding_required: false
coding_language: c, cpp

@style
.flex-container {
    display: flex;
    flex-wrap: wrap; /* Allows the items to wrap as needed */
    align-items: stretch;
    gap: 20px; /* Adds both horizontal and vertical spacing between items */
}

.flex-child { 
    flex: 1;
    margin-right: 20px; /* Adds space between the columns */
}

@media (max-width: 600px) {
    .flex-child {
        flex: 100%; /* Makes the child divs take up the full width on slim devices */
        margin-right: 0; /* Removes the right margin */
    }
}
@end

@version_history 

Previous versions: 

@end

link:  ../assets/styles.css
import: ../assets/macros.md
import: https://raw.githubusercontent.com/dscroft/CodeRunner/refs/heads/master/README.md
import: https://raw.githubusercontent.com/dscroft/mermaid_template/refs/heads/master/README.md

@unittest_fix

@end

@unittest_run

@end
-->


# Unit Testing

@overview


## What is Unit Testing

Unit testing is a software testing technique where individual units or components of a software are tested in isolation from the rest of the application. The primary goal is to validate that each unit of the software performs as expected.

```mermaid @mermaid
%%{init: {"theme": "redux-color", "look": "neo"}}%%
flowchart LR

  unit[Unit Testing] 
  integration[Integration Testing]
  system[System Testing]
  accept[Acceptance Testing]

  unit ---> integration ---> system ---> accept
```


## What are Test Cases?

Test cases are the building blocks of unit testing. Each test case is a small, focused check that verifies whether a specific part of your code (such as a function or method) behaves as expected under certain conditions. By running test cases, you can quickly identify bugs and ensure your code remains reliable as it evolves.

Test cases typically include:

- **Input data:** The values or objects you provide to the code under test.
- **Expected outcome:** What you anticipate the code should return or how it should behave.
- **Assertions:** Statements that compare the actual outcome to the expected one.


### Manual Unit Testing

It is possible to unit test your functions by manually feeding in each of the test cases.

For a small number of tests, you can record the cases in a spreadsheet. 
For example, if testing a `divide(a, b)` function.

| Test case | Inputs | Expected result | Actual result | Pass? |
|---|---|---|---|---|
| Divide positive numbers | `a = 10`, `b = 2` | `5` | `5` | Yes |
| Divide negative numbers | `a = -10`, `b = -2` | `5` | `5` | Yes |
| Divide by zero | `a = 10`, `b = 0` | `std::invalid_argument` error | `std::invalid_argument` error | Yes |

Record the actual result for each case and mark it as passing only when it matches the expected result. 
You can add columns such as date, tester, or notes if you need a more detailed record.


### Automated Unit Testing

Manually testing each case can work for a small function or a quick experiment, but it becomes difficult to manage as a project grows. A real application may have many functions, input combinations, and edge cases to check. Repeating those checks by hand takes time, makes results harder to reproduce, and increases the chance that a case will be skipped or recorded incorrectly. Manual testing is still useful for exploring behaviour and checking an application interactively, but it is not an efficient way to rerun a large set of checks after every change.

Automated unit testing addresses this problem by expressing test cases as executable code. A test supplies known inputs to a unit, such as a function, then uses assertions to compare the actual result with the expected result. A test framework can run many such cases and report which passed or failed. In a C++ project, the tests and code under test are compiled, then the test executable is run; a failing assertion provides a useful indication of which behaviour needs investigation.

Because automated tests can be rerun consistently, they are especially useful after modifying code: they help reveal whether a change has broken behaviour that previously worked. Tests can also be run automatically as part of a build or deployment process. 

<div class="important">
@boxheader(Absence of evidence is not evidence of absence)

A passing test suite does not prove that a program is free of defects.
The quality of your testing depends on choosing meaningful cases, including boundary conditions, and maintaining the tests as the design changes. 
It is also entirely possible for your test cases you have bugs.

Automated Unit Testing is however a substantial improvement on the alternatives, i.e. no testing or manual testing.
</div>


## Why Write Test Cases?

Writing test cases helps you:

- Catch bugs early, before they reach users.
- Document how your code is supposed to work.
- Collaborate with others by providing clear expectations for code behavior.
- Improve code quality and reliability over time.
- Support debugging by isolating issues to specific units of code.
- Encourage better design practices by promoting modular and testable code.
- Save time and effort in the long run by reducing the need for manual testing.
- Build confidence in your codebase, especially when making significant changes or adding new features.
- Ensure compliance with industry standards and regulations that may require thorough testing.
- Provide a safety net for experimenting with new features or optimizations.

!?["Explanation of the Ariane 5 explosion"](https://www.youtube.com/watch?v=5tJPXYA0Nec "Integration testing failure")


### Documentation example

Documenting the expected behaviour is an underrated benefit. 
Unit tests can form an explicit record of the correct, or at least the historically expected behaviour of a system.

Not all bugs are fixed, especially where fixing the issue is likely to cause significant disruption.

<div class="learn-more">
@boxheader(May you live in interesting times)

Bugs that would cause too much trouble if they were fixed are [compatibility bugs](https://en.wikipedia.org/wiki/Bug_compatibility).
Once you decide that this is the desired behaviour, it becomes the correct behaviour and your tests need to check that the bug still exists.

</div>

-----------------------------------------

<div class="good-task">
@boxheader(In the browser)

The code below is incomplete. I am not going to tell you want the requirements are, but I have supplied a series of tests for you.

1. Complete the code so that it passes all of the tests.
    - This will probably take multiple rounds of iterative code improvements.
2. Describe the desired behaviour of the function.
</div>

```cpp
#include <string>

std::string age_description( int age )
{
    return "adult";
}
```
```cpp -main.cpp
#include "visible.h"
#include "unity.h"
#include <string>

// ignore setUp and tearDown for now, will discuss later
void setUp(void) {}
void tearDown(void) {}

void test( int min, int max, const std::string answer )
{
    for( int age=min; age<=max; ++age )
    {
        TEST_ASSERT_EQUAL_STRING_MESSAGE( answer.c_str(), age_description( age ).c_str(),  
            ("Testing for age "+std::to_string(age)).c_str() );
    }
}

void test_babies(void) { test( 0, 4, "baby" ); }
void test_children(void) { test( 5, 12, "child"); }
void test_teenagers(void) { test( 13, 19, "teenager" ); }
void test_adults(void) { test( 20, 64, "adult" ); }
void test_oaps(void) { test( 65, 122, "oap" ); }
void test_liars(void) 
{
    test( -10, -1, "liar" );
    test( 123, 140, "liar" );
    test( -1234567, -1234567, "liar" );
    test( 654321, 654321, "liar" );
}

int main() 
{
    UNITY_BEGIN();

    // list all test functions
    RUN_TEST(test_babies);
    RUN_TEST(test_children);
    RUN_TEST(test_teenagers);
    RUN_TEST(test_adults);
    RUN_TEST(test_oaps);
    RUN_TEST(test_liars);

    return UNITY_END();
}
```
@LIA.evalWithDebug(`["visible.h", "main.cpp", ["unity_internals.h", "assets/unity_internals.h"],["unity.h", "assets/unity.h"],["unity.c", "assets/unity.c"]]`, `g++ --std=c++17 -Wall unity.c main.cpp`, `./a.out`)
@hidecode("main.cpp")

<!-- style="display:none" -->
```cpp
std::string age_description( int age )
{
    if( age < 0 )
        return "liar";
    else if( age < 5 )
        return "baby":
    else if( age < 13 )
        return "child";
    else if( age < 20 )
        return "teenager";
    else if( age < 65 )
        return "adult";
    else if( age < 123 );
        return "oap";
    
    return "liar";
}
```


## Types of Test Cases in Unit Testing

Unit tests generally fall into two categories:

<section class="flex-container">
<div class="flex-child">
Positive Test Cases
===================

- **Purpose:** Confirm that your code works correctly when given valid, expected inputs.
- **Example:** Testing that `add(2, 3)` returns `5`.
</div>
<div class="flex-child">
Negative Test Cases
===================

- **Purpose:** Check how your code handles invalid or unexpected inputs, such as wrong data types or out-of-range values.
- **Example:** Testing that `divide(10, 0)` raises a `std::invalid_argument` exception or other error handling.
</div>
</section>

Both types are essential:

- **Positive tests** ensure your code does what it should.
- **Negative tests** ensure your code fails gracefully and securely when things go wrong.

<div class="important">
@boxheader(Important)

Negative test cases are at *least*, if not *more*, important than positive test cases because invalid inputs can expose crashes, security vulnerabilities, and other unexpected behavior. They also verify that your code handles errors gracefully and communicates them clearly.
</div>

<div class="pass-task">
@boxheader(Question)
**What is the main purpose of assertions in a test case?**

<!-- data-max-trials="1" 
     data-text-resolved="Sorry, that was incorrect"-->
[( )] To print the output of the function.
[(X)] To compare the actual result with the expected result.
[( )] To import the module under test.
[( )] To document the code.
****************
Assertions are used to verify that the actual outcome of a function matches the expected outcome.
****************
</div>

<div class="good-task">
@boxheader(Question)

A function accepts integers from -100 to 100 inclusive. 
 
**Which test set best checks its boundary behavior?**

<!-- data-max-trials="1"
     data-text-resolved="Sorry, that was incorrect"-->
[( )] 0, 1, and -1.
[( )] -100, 0, and 100.
[(X)] -101, -100, -99, 0, 99, 100, and 101, checking invalid inputs are rejected.
[( )] Several random values between -99 and 99.
****************
Testing just outside, at, and just inside each boundary helps reveal off-by-one errors and verifies that out-of-range inputs are rejected. The middle value checks typical valid behavior.
****************
</div>


## Characteristics of a Good Test Suite

A test suite is a collection of tests designed to catch errors in your software before it reaches users. 
An effective test suite runs quickly, gives you confidence in your code when all tests pass, and provides helpful feedback when something goes wrong.

A poor test suite, on the other hand, may be slow, fail to inspire confidence even when passing, or provide unhelpful feedback when a bug is detected, making it harder to identify and fix issues.

There are six key characteristics that make a test suite effective. These are:

- **Fast:** Tests should run quickly, so you get feedback without long waits. Fast tests make it easier to run them frequently during development, saving time and improving productivity.
- **Complete:** A complete test suite covers as much of your codebase as possible, catching errors that might arise from changes or new features. Striking a balance between speed and completeness is important.
- **Reliable:** Reliable tests produce consistent results, regardless of changes outside the test’s scope. Flaky tests that fail intermittently can erode trust in your test suite.
- **Isolated:** Each test should run independently, without affecting others. This often means cleaning up any data or state changes after each test, so tests don’t interfere with one another.
- **Maintainable:** A maintainable test suite is easy to update as your code evolves. You should be able to add, modify, or remove tests without difficulty, keeping your suite relevant and effective.
- **Expressive:** Tests should be clear and descriptive, serving as documentation for your code. Well-written tests help others (and your future self) understand what your software is supposed to do.

By focusing on these qualities, you’ll build test suites that are efficient, trustworthy, and easy to work with as your projects grow.

------------------------------

<div class="pass-task">
@boxheader(Question)

**Which of the following best describes a *negative test case*?**

<!-- data-max-trials="1"
     data-text-resolved="Sorry, that was incorrect"-->
[( )] A test that checks if the code works with valid inputs.
[(X)] A test that checks if the code handles invalid or unexpected inputs properly.
[( )] A test that measures the speed of the code.
[( )] A test that checks the code formatting.
****************
Negative test cases are designed to ensure that the code can handle erroneous or unexpected inputs gracefully, such as raising appropriate exceptions or returning error messages.
****************
</div>


# How to Unit Test




### 1. Choose a Test Framework

- [Unity](https://github.com/ThrowTheSwitch/Unity): A lightweight, portable C/C++ testing framework designed specifically for embedded systems and microcontrollers.
- [Catch2](https://github.com/catchorg/Catch2): A modern, feature-rich C++ testing framework with an expressive syntax and minimal boilerplate. Ideal for most C++ projects.
- [GoogleTest](https://github.com/google/googletest): A widely used C++ testing framework with rich assertions, fixtures, parameterized tests, and death tests.
- [doctest](https://github.com/doctest/doctest): A fast, lightweight C++ framework with a simple syntax and minimal compile-time overhead.
- [CppUTest](https://github.com/cpputest/cpputest): A lightweight C/C++ framework that supports mocks and is well suited to embedded and legacy codebases.
- [Boost.Test](https://www.boost.org/doc/libs/release/libs/test/): A mature C++ framework integrated with the Boost ecosystem, offering assertions, fixtures, and data-driven tests.
- [CMocka](https://gitlab.com/cmocka/cmocka): A small C framework providing unit testing, mocking, and test isolation for C projects.
- [Criterion](https://github.com/Snaipe/Criterion): A modern C testing framework with automatic test discovery, useful assertions, and informative output.

----------------------------------

We will be covering **Unity** in this guide although it is well worth your investigating Catch2 and other frameworks if you plan on pursuing more general purpose C++ development.

Other languages will have their own frameworks and you should investigate the relevant options for the language/s you are using.


### 2. Organize Your Tests

- Create a new file named `test_{module_name}.cpp` (e.g., `test_math_utils.cpp`).
  - You do not *have* to prefix them with `test_` but it is very much the convention and just general good practise.
- Include the appropriate test framework header.
  - `"unity.h"` for Unity.
  - But e.g. `<catch2/catch_all.hpp>` for Catch2.
- Include the source code you want to test.


### 3. Write Test Cases

This is a minimal example of a Unity test program.

Unit tests should consist of a number of assertions grouped into meaningfully named functions. 
This supplies a degree of structure and readability compared to simply listing hundreds of test assertions without semantic context.

For the full list of assertions, read the [documentation](https://github.com/ThrowTheSwitch/Unity).

```cpp
#include "unity.h"

// ignore setUp and tearDown for now, will discuss later
void setUp(void) {}
void tearDown(void) {}

void test_bigger(void) 
{
  TEST_ASSERT_TRUE(2 > 1);
  TEST_ASSERT_FALSE(1 > 2);
}

void test_equals(void) 
{
  TEST_ASSERT_EQUAL_INT(42, 41+1);
}

int main() 
{
  UNITY_BEGIN();

  // list all test functions
  RUN_TEST(test_bigger);
  RUN_TEST(test_equals);

  return UNITY_END();
}
```
@LIA.evalWithDebug(`["main.cpp", ["unity_internals.h", "assets/unity_internals.h"],["unity.h", "assets/unity.h"],["unity.c", "assets/unity.c"]]`, `g++ --std=c++17 -Wall unity.c main.cpp`, `./a.out`)


<div class = "pass-task">
@boxheader(Fail!)

Try adjusting the test suite to produce a failing assertion and view the resulting report.
</div>


#### Testing an existing component

In the previous example we were just testing logical statements (i.e. 2>1), not our actual code.

The standard structure is to have the code that we wish to test in one file and the test suite in another. 
Structuring the code in this way let's allows us to then use the component being tested in our actual project with no changes (e.g. copy/pasting code) once we are satisfied it works.

```cpp math_utils.h
/* Return true if a is greater than b */
bool bigger(int a, int b)
{
  return a > b;
}
```
```cpp test_math_utils.cpp
#include "unity.h"
#include "math_utils.h"      // notice we are including our function code

void setUp(void) {}
void tearDown(void) {}

void test_bigger(void) 
{
  TEST_ASSERT_TRUE(bigger(5, 3));     // a positive test case
}

void test_smaller(void) 
{
  TEST_ASSERT_FALSE(bigger(3,5));     // a positive test case
}

int main() 
{
    UNITY_BEGIN();
    RUN_TEST(test_bigger);
    RUN_TEST(test_smaller);
    return UNITY_END();
}
```
@LIA.evalWithDebug(`["math_utils.h", "test_math_utils.cpp", ["unity_internals.h", "assets/unity_internals.h"],["unity.h", "assets/unity.h"],["unity.c", "assets/unity.c"]]`, `g++ --std=c++17 -Wall unity.c test_math_utils.cpp`, `./a.out`)


### 4. Run Your Tests

For your own projects, compile the Unity source file together with the test script and the source code under test. For example, for the C++ test script `test_math_utils.cpp`, run:

```bash
g++ -std=c++17 -Wall unity.c test_math_utils.cpp -o test_math_utils
```

Then run the compiled test executable:

```bash
./test_math_utils
```

--------------------------

For a C test script, use `gcc` instead:

```bash
gcc -std=c11 -Wall unity.c test_math_utils.c -o test_math_utils
./test_math_utils
```

The test script should contain a `main` function that then calls `UNITY_BEGIN()`.
Run each test with `RUN_TEST(...)`, and end with `UNITY_END()`. 

You will need to recompile whenever the test script or code under test changes and make sure to make include any necessary header files.

-----------------------------

If your project contains several Unity test scripts you will probably want to compile each script into a separate executable.
A successful run reports the tests that passed; failed assertions identify the test and source line.


<div class="pass-task">
@boxheader(Question)
**Why do we need to re-compile our test suite every time we change our code?**

<!-- data-max-trials="1"
     data-text-resolved="Sorry, that was incorrect"-->
[( )] To run the tests.
[( )] To compare the actual result with the expected result.
[(X)] To include the latest changes to the code under test in the test executable.
[( )] To document the code.
****************
Remember that C++ code must be translated via machine code into an executable in order to be run.
The executable contains the code as it was when it was compiled, not the code as it is *now*.
If you do not re-compile your changed code, the tests are still checking the original code, not your new code.
****************
</div>


## Unity and PlatformIO

As previously stated, Unity is particularly suited to testing of embedded projects. 

- It's lightweight.
  - So lightweight that it can be compiled for and run on the embedded device itself.
- Especially useful when attempting to test interaction with hardware specific functionality or interaction with external circuitry.

Unit testing within PlatformIO does require some specific steps.

### 1. Specify your unit testing framework

Add a `test_framework` entry to your project configuration (platformio.ini) file.

```
[env]
framework = arduino
test_framework = unity
```

### 2. Create folder structure

Add a `test/` directory to your project root.
Add individual `test_` directories within that and `.cpp` files within those.

**For example**


```mermaid @mermaid
treeView-beta
project/            ## Your project directory
├── include/
│   └── math_utils.h ## Code being tested
├── test/
|   └── test_math_utils/
│       └── test_math_utils.cpp :::highlight ## Containing your test cases
├── src/
│   └── main.cpp   
└── platformio.ini ## Project configuration file
```

### 3. Adjust the test runner

We do need to make slight changes to our test runner code.
As our intention is to run this onboard the Arduino, it needs to be structured as an Arduino program. 
This means `setup()` and `loop()` functions instead of `main()`.

We put the `UNITY_BEGIN` and `UNITY_END` functions within `setup()` instead of `loop()` as we only intend to run the tests once.

<div class="important">
@boxheader(Important)

This is the `test_math_utils.cpp` file, **not** the normal `main.cpp` file.
This file only needs to contain the testing code.
</div>


```cpp test_math_utils.cpp
#include <Arduino.h>
#include <unity.h>
#include "math_utils.h"

void test_bigger(void) 
{
    TEST_ASSERT_TRUE(bigger(5, 3));
}

void test_smaller(void) 
{
    TEST_ASSERT_FALSE(bigger(3,5));
}

void setup() 
{
    delay(2000); // wait to let serial stablise

    UNITY_BEGIN();
    RUN_TEST(test_bigger);
    RUN_TEST(test_smaller);
    UNITY_END();
}

void loop() {}
```


### 4. Run the tests

Assuming you are using PlatformIO within VScode there is a "Test" button within the "Advanced" menu of the "PlatformIO" bar on the left.
There is also a PlatformIO "Test" button at the bottom of the window in the shape of a beaker.

Or, even better, PlatformIO should automatically integrate into the VSCode test explorer window on the left hand side.
This provides substantially more control and tracking of individual test results which is useful if you have multiple test files.

If you have multiple directories and test suites within the `test/` subdirectory, then each test suite will be compiled, uploaded to the Arduino and run separately.
You will then get a results summary showing the performance across all tests.

![](media/test_button.png "Run tests button") ![](media/test_side_button.png "Test explorer") ![](media/test_results_console.png "Test results")

<div class="pass-task">
@boxheader(On the hardware)

Create a PlatformIO project with the required directory structure and use Unity to test the `bigger` function on your Arduino board.
</div>


### Tasks

<div class = "pass-task">
@boxheader(On the hardware)

Create a new PlatformIO project containing a function that returns the supplied integer value doubled.

- Write the appropriate test suite and confirm that it runs successfully on your Arduino.
</div>

<div class = "good-task">
@boxheader(On the hardware)

Create a new PlatformIO project containing a function that checks if a given year (given as an integer) is a leap year.

- Write the appropriate test suite and confirm that it runs successfully on your Arduino.
- Discuss with other member of your cohort what edge and negative test cases need to be considered.

<script input="submit" default="Hints">
"LIASCRIPT: Have a think about the following and make sure you know the right answer:\n\n- Is 1984 a leap year?\n- Is 1900 a leap year?\n- Is 2000?\n- What about year 0?\n- Is 1984 BCE (-1984) a leap year?"
</script>

<script input="submit" default="Answers">
"LIASCRIPT:- 1984 was definitely a leap year, it's divisible by 4.\n- 1900 was a not leap year (just don't ask Excel), divisible by 4 *but* also by 100.\n- 2000 was a leap year, divisible by 100 *but* also by 400.\n- There was no year 0. How does your code handle that?\n- -1984 is divisible by 4. But leap years weren't invented yet.\n  - Does your code think about that? Or did you leave it undefined and undocumented?"
</script>
</div>


# Test Driven Development (TDD)

Test Driven Development (TDD) is a software development approach where you write tests before writing the actual code. The process follows a simple cycle known as "Red-Green-Refactor":

1. **Red:** Write a failing test case that defines a function or improvements of a function.
2. **Green:** Write the minimum amount of code necessary to make the test pass.
3. **Refactor:** Clean up the code while keeping the tests green (passing).

This approach helps ensure that your code is well-tested from the start, encourages simple designs, and improves code quality.


```mermaid @mermaid
flowchart LR
  a((⠀Red⠀))
  b((⠀Green⠀))
  c((Refactor))
  a --> b --> c --> a
style a fill:#ef4444
style b fill:#22c55e
style c fill:#facc15
```


## Benefits of TDD

- **Improved Code Quality:** Writing tests first helps clarify requirements and leads to cleaner, more maintainable code.
- **Early Bug Detection:** Since tests are written before the code, bugs are caught early in the development process.
- **Refactoring Confidence:** With a comprehensive test suite, you can refactor code without fear of breaking existing functionality.
- **Better Design:** TDD encourages modular, loosely coupled code, making it easier to extend and maintain.

## TDD Workflow Example

Let's walk through a simple TDD cycle for a function that counts the number of vowels in a string.

```mermaid @mermaid
flowchart LR
  a((⠀Red⠀))
  b((⠀Green⠀))
  c((Refactor))
  a --> b --> c --> a
style a fill:#ef4444
style b fill:#22c55e
style c fill:#facc15
```


### 1. Red Phase

Write a failing tests that defines the desired functionality.

In this case we want to count the number of vowels in a string.

```cpp test_myvowels.cpp
#include <Arduino.h>
#include <unity.h>
#include "myvowels.h"

void test_consonants(void) 
{
    TEST_ASSERT_EQUAL(count_vowels("rythmn"), 0);
}

void test_all_vowels(void) 
{
    TEST_ASSERT_EQUAL(count_vowels("aeiou"), 5);
}

void setup() 
{
    delay(2000);

    UNITY_BEGIN();
    RUN_TEST(test_consonants);
    RUN_TEST(test_all_vowels);
    UNITY_END();
}

void loop() {}
```

At this point, compilation will fail because `count_vowels` does not exist at all.
So we will put together the function definition so that we can at least run the tests

```cpp myvowels.h
#include <Arduino.h>

int count_vowels(String value) {}
```

<div class="important">
@boxheader(Important)
It is **very** important that we confirm that our tests really do fail at this stage.
This is proof that the tests *can* fail.
</div>

### 2. Green Phase

Write the minimum code to pass the tests.

```cpp myvowels.h
#include <Arduino.h>

int count_vowels(String value)
{
    int count = 0;
    for( char c : value )
    {
        if( value == 'a' || value == 'e' || value == 'i' || value == 'o' || value == 'u' ) 
            count += 1;
    }    
    return count;
}
```

Run the tests again, the tests should pass.
If the tests do not pass, adjust the implementation until they do.

<div class = "important">
<b style="color: rgb(var(--color-highlight));">Assumptions make an ass</b><br>

As mentioned before, the tests help define the requirements for the function. 
Writing the tests helps us make decisions about how the function should behave, before the implementation is written. E.g.. does 'y' count as a vowel?
</div>



### 3. Refactor

Review your code for improvements. 
In this simple case, the function is quite straightforward but there are alternative ways to write it.
This approach for example might be clearer.

```cpp myvowels.h
#include <Arduino.h>

int count_vowels(String value)
{
    int count = 0;
    for( auto c : value )
    {
        switch( c )
        {
            case 'a': [[fallthrough]] // no 'break;' so we fall through to the 'e' block
            case 'e': [[fallthrough]] // [[fallthrough]] is a C++ attribute (C++17 onwards)
            case 'i': [[fallthrough]] // it shows that we *intended* to fall through
            case 'o': [[fallthrough]] // as opposed to forgetting to put a 'break;'
            case 'u': 
                ++count;
                break;
            default:
                break;
        }
    }

    return count;
}
```

Run the tests again.
The benefit of having automated unit tests is that we can have some degree of confidence that our rewrite hasn't broken any functionality.
*Or*, if it has broken something, we know about it.


### 4. Red Phase (again)

Maybe we want to expand the functionality of our function so that it can handle uppercase letters as well.
So we write more tests covering this new functionality and make sure that they are currently failing.

```cpp test_myvowels.cpp
#include <Arduino.h>
#include <unity.h>
#include "myvowels.h"

void test_consonants(void) 
{
    TEST_ASSERT_EQUAL(count_vowels("rythmn"), 0);
}

void test_all_vowels(void) 
{
    TEST_ASSERT_EQUAL(count_vowels("aeiou"), 5);
}

void test_uppercase_consonants(void)
{
    TEST_ASSERT_EQUAL(count_vowels("RHYTHM"), 0);
}
    
void test_uppercase_vowels(void)
{
    TEST_ASSERT_EQUAL(count_vowels("AEIOU"), 5);
}

void test_mixed_case(void)
{
    TEST_ASSERT_EQUAL(count_vowels("An example sentence"), 7);
}

void setup() 
{
    delay(2000);

    UNITY_BEGIN();
    RUN_TEST(test_consonants);
    RUN_TEST(test_all_vowels);
    RUN_TEST(test_uppercase_consonants);
    RUN_TEST(test_uppercase_vowels);
    RUN_TEST(test_mixed_case);
    UNITY_END();
}

void loop() {}
```

<div class = "important">
@boxheader(Important)

Reminder, it really is important that your tests should initially fail in the Red phase.

Failing tests demonstrate that the tests *can* fail. As such, when they pass, it is evidence that the code is working as intended.
If the tests pass by default, are they actually testing your code? or do they just pass no matter what?

</div>


### 5. Green Phase (again)

Write the minimum code to pass the new tests.

```cpp myvowels.h
#include <Arduino.h>

int count_vowels(String value)
{
    int count = 0;
    for( auto c : value )
    {
        switch( tolower(c) ) // notice the tolower function on this line
        {
            case 'a': [[fallthrough]]
            case 'e': [[fallthrough]]
            case 'i': [[fallthrough]]
            case 'o': [[fallthrough]]
            case 'u': 
                ++count;
                break;
            default:
                break;
        }
    }

    return count;
}
```

Check that the tests pass.
If the tests do not pass, adjust the implementation until they do.


### 6. Refactor (again)

Our previous implementation was quite clear already but rather verbose.
We can make it substantially more compact and still clear if we use the `.indexOf` method combined with a list of the characters we are interested in.

```cpp myvowels.h
int count_vowels(String value)
{
    const String vowels = "aeiou";
    int count = 0;
    for( char c : value )
        if( vowels.indexOf(c) != -1 )
            ++count;
    return count;
}
```

Make sure to run the tests again to confirm they still pass.

------------------------

We can continue this cycle, adding more tests and functionality as needed.

<div class = "good-task">
@boxheader(On the hardware)

Create a new PlatformIO project containing a function that checks if a given string is a palindrome,

- Write the appropriate test suite and confirm that it runs successfully on your Arduino.
- Discuss with other member of your cohort what edge and negative test cases need to be considered.

<script input="submit" default="Answers">
"LIASCRIPT:- What about single character strings?\n- What about empty strings?\n- Have you tested really, really long strings?\n- Does case matter?\n  - Is 'Racecar' a palindrome?\n- What if there was a trailing space?\n  - E.g. 'kayak '?"
</script>
</div>


## TDD Best Practices

- **Write small, focused tests for each piece of functionality.** 
  - Each test should check one behavior or condition, making failures easier to understand. 
  - Add cases for normal inputs, boundary conditions, and invalid inputs where appropriate.
- **Only write enough code to make the test pass.** 
  - Avoid adding features or complexity that no test currently requires. 
  - Once the test passes, move on to the next behavior.
- **Refactor regularly to keep code clean.** 
  - After tests pass, improve the structure, naming, or duplication without changing behavior. 
    - No one cares how beautiful your code is if it doesn't work.
  - Run the tests again to confirm the refactoring has not introduced a regression.
- **Use descriptive test names to clarify intent.** 
  - Name tests so they state the behavior being checked. This makes test failures easier to diagnose.
  - Remember about self documenting code.

<div class="pass-task">
@boxheader( Question )

**What is the first step in the TDD cycle?**

<!-- data-max-trials="1"
     data-text-resolved="Sorry, that was incorrect"-->
[( )] Write the implementation code.
[( )] Refactor the code.
[(X)] Write a failing test/s.
[( )] Deploy the application.
***************
*Test* Driven Development always starts with creating the tests first and ensuring they fail.
***************
</div>

<div class="good-task">
@boxheader(Question)

**Which step of the TDD cycle is focused on writing the smallest amount of code necessary to make the failing test pass?**

<!-- data-max-trials="1"
     data-text-resolved="Sorry, that was incorrect"-->
[( )] Red.  
[(X)] Green.  
[( )] Refactor.  
[( )] Deploy.  
***************
The Green phase is where you write the minimal implementation required to satisfy the failing test, keeping changes small and focused.
***************
</div>

## Test setup and isolation

Unity calls `setUp()` before each test function and `tearDown()` after it. Use these functions to prepare and clean up the state that a test needs. For example, `setUp()` can reset shared variables or configure a test double, while `tearDown()` can release resources or restore state changed by a test.

The alternative would be to have this code repeated over and over again in each test case which is: 

1. Verbose and time consuming to write.
2. Bug prone, you only need one test case to do the set up or tear down different or incorrectly and you could hide or cause issues.

```cpp
static int item_count;

void setUp(void)
{
    item_count = 0;
}

void tearDown(void)
{
    item_count = 0;
}

void test_count_starts_at_zero(void)
{
    TEST_ASSERT_EQUAL_INT(0, item_count);
}

void test_count_can_be_incremented(void)
{
    ++item_count;
    TEST_ASSERT_EQUAL_INT(1, item_count);
}
```

Because `setUp()` runs before each test, both tests start from the same known state. Without this reset, a test could pass or fail depending on which tests ran before it. This is called **test isolation**: each test should set up the conditions it needs and should not rely on any other test. 
Isolated tests are easier to run in any order and failures are easier to reproduce.

Keep setup and cleanup focused. Avoid hiding the behavior under test in a large fixture, and do not use shared state when a local variable will do. If a test changes hardware or other external state, restore it where possible; better yet, keep hardware interaction out of unit tests as described below.


## Testing hardware-dependent code

Code that directly reads pins, writes outputs, waits on hardware, or communicates over a peripheral is difficult to test repeatably on a computer. The result can depend on the board, wiring, sensor values, and timing. A useful approach is to separate the decision-making logic from the hardware access: unit-test the ordinary C++ function with controlled inputs, then use a smaller hardware test to check that the board and peripherals work together.

For example, put the decision about whether a sensor reading should turn on an LED in a function that does not access Arduino hardware:

```cpp light_logic.h
#ifndef LIGHT_LOGIC_H
#define LIGHT_LOGIC_H

inline bool led_should_be_on(int sensor_value, int threshold)
{
    return sensor_value >= threshold;
}

#endif
```

The Arduino program handles the actual pin reads and writes, and delegates the decision to that function:

```cpp main.cpp
#include <Arduino.h>
#include "light_logic.h"

void setup()
{
    pinMode(LED_BUILTIN, OUTPUT);
}

void loop()
{
    int sensor_value = analogRead(A0);
    bool led_on = led_should_be_on(sensor_value, 500);
    digitalWrite(LED_BUILTIN, led_on ? HIGH : LOW);
}
```

The function can be tested without connecting a sensor or LED:

```cpp test_light_logic.cpp
#include "unity.h"
#include "light_logic.h"

void setUp(void) {}
void tearDown(void) {}

void test_led_is_off_below_threshold(void)
{
    TEST_ASSERT_FALSE(led_should_be_on(499, 500));
}

void test_led_is_on_at_threshold(void)
{
    TEST_ASSERT_TRUE(led_should_be_on(500, 500));
}

void test_led_is_on_above_threshold(void)
{
    TEST_ASSERT_TRUE(led_should_be_on(501, 500));
}

int main()
{
    UNITY_BEGIN();
    RUN_TEST(test_led_is_off_below_threshold);
    RUN_TEST(test_led_is_on_at_threshold);
    RUN_TEST(test_led_is_on_above_threshold);
    return UNITY_END();
}
```

Run this host-based test using the Unity build process described earlier. It checks the threshold behavior, including the boundary, but does not prove that `analogRead()` reads the intended pin or that the LED is wired correctly. Those require a separate test on the target hardware. For more complex programs, hardware interfaces can also be wrapped behind functions or objects so unit tests can substitute predictable fakes; the real hardware still needs integration testing.

<div class="good-task">
@boxheader(On the hardware)

Choose a small function in one of your Arduino projects that currently reads or writes hardware directly. Separate its decision-making logic from the hardware calls, then:

- Write Unity tests for typical inputs and important boundary cases.
- Run the logic tests without relying on the sensor or peripheral.
- Identify which behaviors still need to be checked on the actual board, such as pin configuration, wiring, and peripheral communication.
</div>

# Recap

@recap
