# 2.1 Avoid cognitive overload

| | Don’t do this | Do this |
| -- | -- | -- |
| Combined statement | `amount = int(input("Enter the amount"))` | `response = input("Enter the amount")`<br />`amount = int(response)`|
| Combined statement | `print(get_total(n1, n2))` | `total = get_total(n1, n2)`<br />`print(total)`|

# 2.2 Function names

Begin function and method names with a verb except where they are implementing a standard algorithm (in which case use the algorithm name).

For example, `calculate_pay` or `validate_input` (case depends on language used) or `linear_search`.

# Class, structure, module, and property names

Begin class, structure, module, and property names with a noun.

For example, `EmployeeName` (case depends on language used)

# 2.3 Explaining code in content

## Subroutines

In any content that references a subroutine, the term subroutine, function or procedure should be used as appropriate. Remember to focus on the CS distinction between procedures and functions, and use the term subroutine if clearer. 

The subroutine call does not need to be shown but it must be clear in the narrative that nothing will happen unless it is called. 

## Parameters and arguments

* A **parameter** represents a value that the subroutine expects you to pass when you call it. The subroutine's declaration defines its parameters. 

* Use the term **argument** when describing a value that is passed to a subroutine. 

## Code segments

In any content that references a code segment (part of a subroutine), the content should use the term "code segment" or "code example" but not "subroutine" or "program".