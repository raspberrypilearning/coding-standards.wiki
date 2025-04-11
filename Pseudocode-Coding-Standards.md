# 1. Change history

## Process for agreeing changes 

All updates to standards should be agreed by the Ada Senior Learning Manager and recorded in the change history log below. If a proposed change will have a significant impact (i.e. it will necessitate existing code samples to be updated) it must be discussed and signed off at a team meeting. 

## Change history log

| Date  | Change (most recent at top)  |
|---|---|
| 20/03/25 | Added section for JavaScript standards |
| 04/03/25 | Added section for Ada pseudocode standards |
| 06/08/24 | Added section for SQL standards |
| 22/12/22 | Added section for Java coding standards |
| 21/12/22 | Added section for VB coding standards |
| 01/11/22 | Changed licence |
| 08/04/22 | Updated to remove need for docstring (or similar) on platform version of subroutines |
| 07/04/22 | Wiki updated to reflect decisions from meeting on subroutines and discussions on code at content meet on 5/4/22|
| 06/04/22 | Decision on how to use [subroutines on the platform](https://docs.google.com/document/d/1S_MuSYhM3fMepkyELiBLfhlFDHSUjEKNcI4arAM0AxQ/edit) |
| 18/01/22 | Added more information on how to format code on the platform  |

# 2. General coding style

## Avoid cognitive overload

| | Don’t do this | Do this |
| -- | -- | -- |
| Combined statement | `amount = int(input("Enter the amount"))` | `response = input("Enter the amount")`<br />`amount = int(response)`|
| Combined statement | `print(get_total(n1, n2))` | `total = get_total(n1, n2)`<br />`print(total)`|

## Function names

Begin function and method names with a verb except where they are implementing a standard algorithm (in which case use the algorithm name).

For example, `calculate_pay` or `validate_input` (case depends on language used) or `linear_search`.

## Class, structure, module, and property names

Begin class, structure, module, and property names with a noun.

For example, `EmployeeName` (case depends on language used)

