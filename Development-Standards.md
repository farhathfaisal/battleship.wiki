## Tools:

IcsharpeCode

## Development Standards:

**Coding conventions are used for the following purposes:**

They create a consistent look to the code, so that readers can focus on content, not layout.

They enable readers to understand the code more quickly by making assumptions based on previous experience.

They facilitate copying, changing, and maintaining the code.

They demonstrate C# best practices.


**Naming Conventions: **

In short examples that do not include using directives, use namespace qualifications. If you know that a namespace is imported by default in a project, you do not have to fully qualify the names from that namespace.
Layout Conventions: Good layout uses formatting to emphasise the structure of your code and to make the code easier to read. 


**Layout Conventions:**

Write only one statement per line.

Write only one declaration per line.

If continuation lines are not indented automatically, indent them one tab stop (four spaces).

Add at least one blank line between method definitions and property definitions.

Use parentheses to make clauses in an expression apparent


**Commenting Conventions:**

Place the comment on a separate line, not at the end of a line of code.
Begin comment text with an uppercase letter.
End comment text with a period.


**Language Guidelines: **

The following sections describe practices that is used to prepare code.


**String Data Type: **

Use the + operator to concatenate short strings


**Implicitly Typed Local Variables:**

Use implicit typing for local variables when the type of the variable is obvious from the right side of the assignment, or when the precise type is not important.

Use implicit typing to determine the type of the loop variable in for and foreach loops.


**Unsigned Data Type: **

In general, use int rather than unsigned types. The use of int is common throughout C#, and it is easier to interact with other libraries when you use int.


**Arrays: **

Use the concise syntax when you initialise arrays on the declaration line.


**Delegates: **

Use the concise syntax to create instances of a delegate type.

try-catch and using Statements in Exception Handling:

Use a try-catch statement for most exception handling.

Simplify your code by using the C# using statement. If you have a try-finally statement in which the only code in the finally block is a call to the Dispose method, use a using statement instead.


**&& and || Operators:**

 To avoid exceptions and increase performance by skipping unnecessary comparisons, use && instead of & and || instead of | when you perform comparisons.


**New Operator: **

Use the concise form of object instantiation, with implicit typing, as shown in the following declaration.

Use object initializers to simplify object creation.


References for the Coding Standards: https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions
