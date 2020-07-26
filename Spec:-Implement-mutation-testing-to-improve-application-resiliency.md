Mutation testing, which got its start back in the 1960s, injects faults into your code to see how well a battery of tests can detect the change. Code changed in this way becomes a “mutation,” and the goal is to make sure that your suite of tests can “kill the mutant” by having one or more tests fail.
A code mutation is a minor change that affects the overall behaviour of that code. Examples include:
•	Replacing arithmetic operators, such as switching a plus with a minus, or a plus with an increment operator, or an asterisk with a double asterisk
•	Changing logical operators, such as swapping a “>” with a “<”, or a “>=”
•	Removing a line of code
•	Setting an assignment to a hard-coded value instead of a variable
Because this type of testing requires fast feedback, it's best suited for unit tests. When you create a mutant, the battery of unit tests gets run. If even one test fails, then you have caught, or "killed," the mutant. But if all the tests pass, you can set aside the mutant code, or perhaps print it out for the user so that you can build a unit test for it later.

There are different types of mutation testing libraries that support Java, they are Jester, Simple Jester, Jumble, PIT, μJava and javaLanche. (https://pitest.org/java_mutation_testing_systems/)
 PIT seems to be our best option as it supports Maven, it is also actively developed and supported. You can read more about PIT in the link below: http://pitest.org/
It also looks pretty easy to add it to our Maven and configure it
https://pitest.org/quickstart/maven/
