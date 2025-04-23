# 4.1 Variables, constants, and assignment
| Concept / construct | Pseudocode                              | Example               |
|---------------------|-----------------------------------------|-----------------------|
| Constant            | Capitalised snake case `MY_CONSTANT`    | `BIRTH_YEAR`          |
| Variable            | Lower_case snake case `my_variable`     | `user_name`           |
| Global variable     | Denoted by capitalised `GLOBAL` keyword | `GLOBAL score`        |
| Assignment operator | Single equals sign `=`                  | `user_name = "Biffo"` |

A variable is declared the first time a value is assigned. It assumes the data type of the value it is given. Variables declared inside a function or procedure are local to that subroutine.

# 4.2 Data types and casting


Concept / construct | Pseudocode | Example
-- | -- | --
String | Double quotes | `user_name = "Bobi"`
Integer | Whole number, positive or negative | `score = 230`
Float | Real number, positive or negative | `temperature = -23.4`
Datetime | Represents dates and times | `midnight = STR_TO_TIME("00:00", "HH:mm")`
Boolean values | `True, False` | `found = False`
Null values | `Null` | `this_node.next = Null`
Cast to string | `STR()` | `STR(age)`
Cast to integer | `INT()` | `INT("5")`
Cast to float | `FLOAT()` | `FLOAT("5.2")`
Cast to date | `STR_TO_DATE(string, format)` | `STR_TO_DATE("1/1/2022", "dd MMM yyyy")` Formats date as: `01 Jan 2022`
Cast to time | `STR_TO_TIME(string, format)` | `STR_TO_TIME("11:25:40", "HH:mm")` Formats time as: `11:25`

# 4.3 Operators

## Arithmetic operators

Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Plus, minus, multiply, divide | `+, -, *, /` | `3 * 4` |  
Exponentiation | `**` | `2 ** 3` | Result is 8
Modulo (remainder) | `MOD` | `7 MOD 2` | Result is 1
Integer / floor division | `DIV` | `7 DIV 2` | Result is 3



## Binary shift operators


Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Binary left shift | `<<` | `001 << 1` | Result is 010
Binary right shift | `>>` | `110 >> 1` | Result is 011

## Comparison operators


Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Equal to | `==` | `score == 10` | If score is 5,returns False
Not equal to | `!=` | `score != 6` | If score is 5,returns True
Greater than | `>` | `score > 7` | If score is 5,returns False
Greater than or equal to | `>=` | `score >= 5` | If score is 5,returns True
Less than | `<` | `score < 9` | If score is 5,returns True
Less than or equal to | `<=` | `score <= 4` | If score is 5,returns False

## Logical operators

Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
and | `AND` | `score == 5 AND attempts < 5` | If `score` is 5 and `attempts` is 3,returns `True`
or | `OR` | `score == 5 OR attempts < 5` | If `score` is 6 and `attempts` is 3,returns `True`
not | `NOT` | `IF NOT already_guessed` | If `already_guessed` is `False`,returns `True`

# 4.4 Comments

Concept / construct | Pseudocode | Example
-- | -- | --
Single line comment | `//` | `// This is a comment`
Multi line comment | `/* ... */` | `/* I need a long comment that goes over several lines */`

# 4.5 Input and output

Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
User input | `INPUT(prompt)` | `user_age = INPUT("Enter your age")` | Inputs are assumed to be received as strings
Output | `PRINT(data to print)` | `PRINT(user_age)PRINT("Hello")` |  
Concatenation within print string | `+` | `PRINT("Hello " + name)PRINT ("The total is: " + STR(total))` |  


# 4.6 Exception handling

construct | Pseudocode | Example
-- | -- | --
Exception handling | <pre>TRY<br/>    _statement block_<br/>CATCH (EXCEPTION)<br/>    _statement block_<br/>FINALLY<br/>    _statement block_<br/>ENDTRY</pre> | <pre>TRY<br/>    user_input = INPUT()<br/>    number = INT(user_input)<br/>CATCH (EXCEPTION)<br/>    PRINT("You must enter a numeric value")<br/>ENDTRY</pre>



# 4.7 Selection


Concept / construct | Pseudocode | Example
-- | -- | --
If – else if – else | <pre>IF _condition_ THEN<br/>    _statement block_<br/>ELSEIF _condition_ THEN <br/>    _statement block_<br/>ELSE<br/>    _statement block_<br/>ENDIF</pre> | <pre>IF answer == 5 THEN<br/>    PRINT("Correct!")<br/>ELSEIF answer == 6 THEN<br/>    PRINT("Almost")<br/>ELSE<br/>    PRINT("Incorrect!")<br/>ENDIF</pre>
Switch/case | <pre>SWITCH _identifier_<br/>   CASE value:<br/>        statement block<br/>   CASE value:<br/>        statement block<br/>   DEFAULT:<br/>        statement block<br/>ENDSWITCH </pre> | <pre>SWITCH menu_choice<br/>    CASE "1":<br/>        PRINT("Menu 1")<br/>   CASE "2":<br/>        PRINT("Menu 2")<br/>    DEFAULT:<br/>        PRINT("Welcome")<br/>ENDSWITCH</pre>




# 4.8 Iteration


Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Count controlled loop | <pre>FOR _var_ = _value_ TO _value_<br/>    _statement block_<br/>NEXT _var_</pre> | <pre>FOR i = 1 TO 10<br/>    PRINT(i) NEXT i</pre> | Prints 1–10 inclusive
Count controlled loop with step | <pre>FOR _var_ = _value_ TO _value_ STEP _value_<br/>    _statement block_<br/>NEXT _var_</pre> | <pre>FOR i = 10 TO 30 STEP 5<br/>    PRINT(i)<br/>NEXT i</pre> | Prints 10, 15, 20, 25, 30
For each loop | <pre>FOREACH var IN collection<br/>        statement block<br/> 	NEXT var</pre> | <pre>FOREACH letter IN word<br/>    PRINT(letter)<br/>NEXT letter</pre> | word = "frog"<br/>Prints f<br/>r<br/>o<br/>g
Condition controlled loop<br/> (While ...) | <pre>WHILE _condition_<br/>    _statement block_<br/>ENDWHILE</pre> | <pre>WHILE a < 5<br/>    a = a + 1<br/>ENDWHILE</pre> |  
Condition controlled loop<br/> (Do ... while) | <pre>DO<br/>    _statement block_<br/>WHILE _condition_</pre> | <pre>DO<br/>    a = a + 1<br/>WHILE a < 10</pre> |  
Condition controlled loop<br/> (Repeat ... until) | <pre>REPEAT<br/>    _statement block_<br/>UNTIL _condition_</pre> | <pre>REPEAT<br/>    a = a + 1<br/>UNTIL a >= 10</pre> |  

# 4.9 String handling


Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Length of string | LEN(string) | LEN("apple") | Returns 5
Convert string to upper case | UPPER(string) | UPPER("apple") | Returns "APPLE"
Convert string to lower case | LOWER(string) | LOWER("APPLE") | Returns "apple"
Split a string into an array based on a given separator value | SPLIT(string, character) | SPLIT("Artist,Title,Duration", ",") | Returns ["Artist", "Title", "Duration"]
Returns a substring containing a specified number of characters from the original string | MID(string, startIndex, numberOfCharacters) | my_string = "My apple pie"              MID(my_string, 3, 5) | Returns "apple"
Returns the left characters from a string | LEFT(string, numberOfCharacters) | my_string = "My apple pie"             LEFT(my_string, 2) | Returns "My"
Returns the right characters from a string | RIGHT(string, numberOfCharacters) | my_string = "My apple pie"             RIGHT(my_string, 3) | Returns "pie"
Index of a character in a string | INDEXOF(string, character) | word = "apple" INDEXOF(word, "p") | Returns the first occurrence of the specified value, in this case 1.
Get the character at a specified location | identifier[index] | word = "apple"word[0] | Returns "a"
Strip characters from the start and end of a string | STRIP(string)STRIP(string,chars) | STRIP("  Computer Science  ")STRIP("Mr Burrows MSc",   "Mr Sc") | Returns "Computer Science"Returns "Burrows"
Test for a sequence of characters in a string | CONTAINS(string, substring) | CONTAINS("Computer", "omp") | Returns True
String concatenation | + | size = "big"   my_string = "I am a " + size + " string" |  

<br class="Apple-interchange-newline">

<table>
<thead>
<tr>
  <th style="width:20%">Concept / construct</th>
  <th style="width:30%">Pseudocode</th>
  <th style="width:30%">Example</th>
  <th style="width:20%">Notes</th>
  </tr>
</thead>

<tbody>
<tr>
  <td>Length of string</td>
  <td><code>LEN(<em>string</em>)</code></td>
  <td><code>LEN("apple")</code></td>
  <td>Returns 5</td>
</tr>

<tr>
  <td>Convert string to upper case</td>
  <td><code>UPPER(<em>string</em>)</code></td>
  <td><code>UPPER("apple")</code></td>
  <td>Returns "APPLE"</td>
</tr>

<tr>
  <td>Convert string to lower case</td>
  <td><code>LOWER(<em>string</em>)</code></td>
  <td><code>LOWER("APPLE")</code></td>
  <td>Returns "apple"</td>
</tr>


<tr>
  <td>Split a string into an array based on a given separator value</td>
  <td><code>SPLIT(<em>string</em>, <em>character</em>)</code></td>
  <td><code>SPLIT("Artist,Title,Duration", ",")</code></td>
  <td>Returns ["Artist", "Title", "Duration"]</td>
</tr>
<tr>
  <td>Returns a substring containing a specified number of characters from the original string</td>
  <td><code>MID(<em>string, startIndex, numberOfCharacters</em>)</code></td>
  <td><code>my_string = "My apple pie"<br>
             MID(my_string, 3, 5)</code></td>
  <td>Returns "apple"</td>
</tr>
<tr>
  <td>Returns the left characters from a string</td>
  <td><code>LEFT(<em>string, numberOfCharacters</em>)</code></td>
  <td><code>my_string = "My apple pie"<br>
            LEFT(my_string, 2)</code></td>
  <td>Returns "My"</td></td>
</tr>
<tr>
  <td>Returns the right characters from a string</td>
  <td><code>RIGHT(<em>string, numberOfCharacters</em>)</code></td>
  <td><code>my_string = "My apple pie"<br>
            RIGHT(my_string, 3)</code></td>
  <td>Returns "pie"</td>
</tr>

<tr>
  <td>Index of a character in a string</td>
  <td><code>INDEXOF(<em>string, character</em>)</code></td>
  <td><code>word = "apple"<br>
INDEXOF(word, "p")</code></td>
  <td>Returns the first occurrence of the specified value, in this case 1.</td>
</tr>

<tr>
  <td>Get the character at a specified location</td>
  <td><code><em>identifier</em>[<em>index</em>]</code></td>
  <td><code>word = "apple"<br>word[0]</code></td>
  <td>Returns "a"</td>
</tr>

<tr>
  <td>Strip characters from the start and end of a string</td>
  <td><code>STRIP(<em>string</em>)</code><br>
  <br>
  <code>STRIP(<em>string,chars</em>)</code></td>
  
  <td><code>STRIP("  Computer Science  ")</code><br>
  <br>
  <code>STRIP("Mr Burrows MSc",<br>
  "Mr Sc")</code></td>
  <td>Returns "Computer Science"<br>
  <br>
  Returns "Burrows"<br></td>
</tr>

<tr>
  <td>Test for a sequence of characters in a string</td>
  <td><code>CONTAINS(<em>string, substring</em>)</code></td>
  <td><code>CONTAINS("Computer", "omp")<br></code></td>
  <td>Returns True</td>
</tr>

<tr>
  <td>String concatenation</td>
  <td><code>+</code></td>
  <td><code>size = "big"<br>
  my_string = "I am a " + size + " string"</code></td>
  <td></td>
</tr>
</tbody>
</table>

# 4.10 File handling

<table>
<thead>
<tr>
  <th style="width:20%">Concept / construct</th>
  <th style="width:30%">Pseudocode</th>
  <th style="width:30%">Example</th>
  <th style="width:20%">Notes</th>
  </tr>
</thead>
<tbody>
<tr>
  <td>Create a file</td>
  <td><code>CREATE_FILE(<em>filename</em>)</code></td>
  <td><code>CREATE_FILE("example.txt")</code></td>
  <td></td>
</tr>
<tr>
  <td>Open file for reading</td>
  <td><code><em>identifier</em> = OPEN_READ(<em>filename</em>)</code></td>
  <td><code>my_file = OPEN_READ("example.txt")</code></td>
  <td>Function returns a file handle</td>
</tr>
<tr>
  <td>Open file for writing (overwrite)</td>
  <td><code><em>identifier</em> = OPEN_WRITE(<em>filename</em>)</code></td>
  <td><code>my_file = OPEN_WRITE("notes.txt")</code></td>
  <td>Function returns a file handle</td>
</tr>

<tr>
  <td>Open file for writing (append)</td>
  <td><code><em>identifier</em> = OPEN_APPEND(<em>filename</em>)</code></td>
  <td><code>my_file = OPEN_APPEND("notes.txt")</code></td>
  <td>Function returns a file handle</td>
</tr>

<tr>
  <td>Read a line from a file</td>
  <td><code><em>identifier</em> = <em>file_handle</em>.READ_LINE()</code></td>
  <td><code>data_line = my_file.READ_LINE()</code></td>
  <td></td>
</tr>

<tr>
  <td>Read all lines from a file</td>
  <td><code><em>identifier</em> = <em>file_handle</em>.READ_ALL()</code></td>
  <td><code>data_lines = my_file.READ_ALL()</code></td>
  <td></td>
</tr>

<tr>
  <td>Write single line to a file</td>
  <td><code><em>file_handle</em>.WRITE_LINE(<em>string</em>)</code></td>
  <td><code>my_file.WRITE_LINE(data_line)</code></td>
  <td></td>
</tr>

<tr>
  <td>Write multiple lines to a file</td>
  <td><code><em>file_handle</em>.WRITE_ALL(<em>data</em>)</code></td>
  <td><code>my_file.WRITE_ALL(data_lines)</code></td>
  <td></td>
</tr>

<tr>
  <td>Close a file</td>
  <td><code><em>file_handle</em>.CLOSE()</code></td>
  <td><code>my_file.CLOSE()</code></td>
  <td></td>
</tr>

<tr>
  <td>Detect EOF</td>
  <td><code><em>file_handle</em>.END_OF_FILE()</code></td>
  <td><code>my_file.END_OF_FILE()</code></td>
  <td>Returns Boolean</td>
</tr>
</tbody>
</table>

# 4.11 Subroutines

<table>
<thead>
<tr>
<th style="width:20%">Concept / construct</th>
<th style="width:30%">Pseudocode</th>
<th style="width:30%">Example</th>
<th style="width:20%">Notes</th>
</thead>
<tbody>
</tr>

<tr>
	<td>Function </td>
	<td><code>FUNCTION <em>identifier(parameters)</em><br>
    &nbsp;&nbsp;<em>statements</em><br>
	ENDFUNCTION</code>
    </td>
	<td><code>FUNCTION add_numbers(a, b)<br>
     &nbsp;&nbsp;c = a + b<br>
    &nbsp;&nbsp;RETURN c<br>
	ENDFUNCTION</code>
    </td>
	<td>A function will always return a value. Function names will be in lower case with words linked by underscores.</td>
</tr>

<tr>
	<td>Procedure </td>
	<td><code>PROCEDURE <em>identifier(parameters)</em><br>
    &nbsp;&nbsp;<em>statements</em><br>
	ENDPROCEDURE</code></td>
	<td><code>PROCEDURE multiply_numbers(a, b)<br>
     &nbsp;&nbsp;c = a * b<br>
     &nbsp;&nbsp;PRINT(c)<br>
	ENDPROCEDURE</code></td>
	<td>A procedure will **not** return a value. Procedure names will be in lower case with words linked by underscores.</td>
</tr>

<tr>
	<td>Call a subroutine </td>
	<td><code><em>identifier(parameters)</em></code></td>
	<td><code>multiply_numbers(2, 3)</code></td>
	<td></td>
</tr>


<tr>
	<td>Call a function and store the return value</td>
	<td><code><em>return_value</em> = <em>identifier(parameters)</em></code></td>
	<td><code>total = add_numbers(3, 4)</code></td>
	<td>Assumes a single return value (a tuple will be specified where multiple values need to be returned).</td>
</tr>

<tr>
	<td>Explicitly passing parameters by value / by reference</td>
	<td><code>PROCEDURE <em>identifier(x</em>:BYVAL, <em>y</em>:BYREF)<br>
   &nbsp;&nbsp;<em>statements</em><br>
	ENDPROCEDURE<code></td>
	<td><code>PROCEDURE find(item:BYVAL, mylist:BYREF)<br>
    &nbsp;&nbsp;PRINT(item)<br>
    &nbsp;&nbsp;PRINT(mylist)<br>
	ENDPROCEDURE</code></td><br>
	<td>Unless explicitly stated, simple variables are assumed to be passed by value; arrays and objects are assumed to be passed by reference.</td>
</tr>
</tbody>
</table>

# 4.12 Arrays

<table>
<thead>
<tr>
  <th style="width:20%">Concept / construct</th>
  <th style="width:30%">Pseudocode</th>
  <th style="width:30%">Example</th>
  <th style="width:20%">Notes</th>
  </tr>
</thead>
<tbody>
<tr>
  <td>Declaration without initialisation</td>
  <td><code>ARRAY <em>identifier</em>[<em>size</em>]<br><br>
ARRAY <em>identifier</em>[<em>size</em>,<em>size</em>]</code></td>
  <td><code>ARRAY animals[2]<br><br>
ARRAY board[3,2]</code></td>
  <td>For arrays with more dimensions (e.g. a 3D array), continue with the same syntax pattern.</td>
</tr>

<tr>
  <td>Declaration with initialisation</td>
  <td><code>ARRAY <em>identifier</em> = [<em>item1</em>,<em>item2</em>]<br><br>
ARRAY <em>identifier</em> = [<br>
&nbsp;&nbsp;[<em>item1</em>,<em>item2</em>],<br>
&nbsp;&nbsp;[<em>item3</em>,<em>item4</em>],<br>
&nbsp;&nbsp;[<em>item5</em>,<em>item6</em>]<br>
]</code></td>
  <td><code>ARRAY animals = ["Dog","Cow"]<br><br>
ARRAY board = [<br>
&nbsp;&nbsp;["a","b"], <br>
&nbsp;&nbsp;["c","d"],<br>
&nbsp;&nbsp;["e","f"]<br>
]</code></td>
  <td></td>
</tr>

<tr>
  <td>Access an item</td>
  <td><code><em>identifier</em>[<em>index</em>]<br><br>
<em>identifier</em>[<em>index</em>,<em>index</em>]</code></td>
  <td><code>animals[0]<br><br>
board[0,1]</code></td>
  <td>Arrays are zero indexed.</td>
</tr>

<tr>
  <td>Update an element</td>
  <td><code><em>identifier</em>[<em>index</em>] = <em>item</em><br><br>
<em>identifier</em>[<em>index</em>,<em>index</em>] = <em>item</em></code></td>
  <td><code>animals[0] = "Sheep"<br><br>
board[0,1] = "pawn"</code></td>
<td></td>
</tr>

<tr>
  <td>Length of an array</td>
  <td><code>LEN(<em>identifier</em>)</code></td>
  <td><code>LEN(animals)</code></td>
<td>Returns the total number of slots in the array.</td>
</tr>

<tr>
  <td>Check for a value in an array</td>
  <td><code><em>identifier</em>.CONTAINS(<em>value</em>)</code></td>
  <td>
    <code>animals = ["Dog","Cow"]<br><br>
    animals.CONTAINS("Cow")</code>
  </td>
<td>This would return <code>True</code></td>
</tr>

<tr>
  <td>Remove a value at a given index</td>
  <td><code><em>identifier</em>.REMOVE(<em>index</em>)</code></td>
  <td>
    <code>animals = ["Dog","Cow"]<br><br>
    animals.REMOVE(0)</code>
  </td>
  <td>The array would be:<br>
    <code>["","Cow"]</code></td>
</tr>
</tbody>
</table>

# 4.13 Lists

<table>
<thead>
<tr>
  <th style="width:20%">Concept / construct</th>
  <th style="width:30%">Pseudocode</th>
  <th style="width:30%">Example</th>
  <th style="width:20%">Notes</th>
  </tr>
</thead>
<tbody>
<tr>
  <td>Declaration without initialisation</td>
  <td><code>LIST <em>identifier</em> = []<br><br>
LIST <em>identifier</em> = [][]</code></td>
  <td><code>LIST animals = []<br><br>
LIST board = [][]</code></td>
  <td>For lists with more dimensions (e.g. a 3D list), continue with the same syntax pattern.</td>
</tr>

<tr>
  <td>Declaration with initialisation</td>
  <td><code>LIST <em>identifier</em> = [<em>item1</em>,<em>item2</em>]<br><br>
LIST <em>identifier</em> = [<br>
&nbsp;&nbsp;[<em>item1</em>,<em>item2</em>],<br>
&nbsp;&nbsp;[<em>item3</em>,<em>item4</em>],<br>
&nbsp;&nbsp;[<em>item5</em>,<em>item6</em>]<br>
]</code></td>
  <td><code>LIST animals = ["Dog","Cow"]<br><br>
LIST board = [<br>
&nbsp;&nbsp;["a","b"], <br>
&nbsp;&nbsp;["c","d"],<br>
&nbsp;&nbsp;["e","f"]<br>
]</code></td>
  <td></td>
</tr>

<tr>
  <td>Access an item</td>
  <td><code><em>identifier</em>[<em>index</em>]<br><br>
<em>identifier</em>[<em>index</em>,<em>index</em>]</code></td>
  <td><code>animals[0]<br><br>
board[0,1]</code></td>
  <td>Lists are zero indexed.</td>
</tr>

<tr>
  <td>Update an element</td>
  <td><code><em>identifier</em>[<em>index</em>] = <em>item</em><br><br>
<em>identifier</em>[<em>index</em>,<em>index</em>] = <em>item</em></code></td>
  <td><code>animals[0] = "Sheep"<br><br>
board[0,1] = "pawn"</code></td>
<td></td>
</tr>

<tr>
  <td>Length of a list</td>
  <td><code>LEN(<em>identifier</em>)</code></td>
  <td><code>LEN(animals)</code></td>
<td>Returns the number of items stored in the list.</td>
</tr>

<tr>
  <td>Append an item to the end of a list</td>
  <td><code><em>identifier</em>.APPEND(<em>value</em>)</code></td>
  <td>
    <code>animals = ["Dog","Cow"]<br><br>
    animals.APPEND("Horse")</code>
  </td>
  <td>The list would be:<br>
    <code>["Dog","Cow", "Horse"]</code></td>
</tr>

<tr>
  <td>Insert an item at a specified index</td>
  <td><code><em>identifier</em>.INSERT(<em>index</em>, <em>value</em>)</code></td>
  <td>
    <code>animals = ["Dog","Cow"]<br><br>
    animals.INSERT(1, "Duck")</code>
  </td>
  <td>The list would be:<br>
    <code>["Dog","Duck", "Cow"]</code></td>
</tr>

<tr>
  <td>Check for a value in a list</td>
  <td><code><em>identifier</em>.CONTAINS(<em>value</em>)</code></td>
  <td>
    <code>animals = ["Dog","Cow"]<br><br>
    animals.CONTAINS("Cow")</code>
  </td>
<td>This would return <code>True</code></td>
</tr>

<tr>
  <td>Remove a value at a given index</td>
  <td><code><em>identifier</em>.REMOVE(<em>index</em>)</code></td>
  <td>
    <code>animals = ["Dog","Cow"]<br><br>
    animals.REMOVE(0)</code>
  </td>
  <td>The list would be:<br>
    <code>["Cow"]</code></td>
</tr>

<tr>
  <td>Pop the last item from the list</td>
  <td><code><em>identifier</em>.POP(<em>index</em>)</code></td>
  <td>
    <code>last_item = animals.POP()</code>
  </td>
  <td>Removes the last item and returns the popped value.</td>
</tr>
</tbody>
</table>

# 4.14 Dictionaries

<table>
<thead>
<tr>
  <th style="width:20%">Concept / construct</th>
  <th style="width:30%">Pseudocode</th>
  <th style="width:30%">Example</th>
  <th style="width:20%">Notes</th>
  </tr>
</thead>
<tbody>
<tr>
  <td>Declaration without initialisation</td>
  <td><code>DICTIONARY <em>identifier</em> = {}</td>
  <td><code>DICTIONARY months = {}</code></td>
  <td></td>
</tr>

<tr>
  <td>Declaration with initialisation</td>
  <td><code>DICTIONARY <em>identifier</em> = {<em>key1</em> : <em>value1</em>, <em>key2</em> : <em>value2</em>, <em>key3</em> : <em>value3</em>}</code></td>
  <td><code>DICTIONARY months = {"January" : 31, <br>"February" : 28, <br>"March" : 31, <br>"April" : 30}</code></td>
  <td></td>
</tr>

<tr>
  <td>Retrieve a value associated with a key</td>
  <td><code><em>identifier</em>[<em>key</em>]</code></td>
  <td><code>days_in_march = months["March"]</code></td>
  <td>This will return the value 31 from the key "March".</td>
</tr>

<tr>
  <td>Update a value associated with a key</td>
  <td><code><em>identifier</em>[<em>key</em>] = <em>value</em></code></td>
  <td><code>months["February"] = 29</code></td>
<td></td>
</tr>

<tr>
  <td>Insert a new key-value pair</td>
  <td><code><em>identifier</em>[<em>key</em>] = <em>value</em></code></td>
  <td><code>months["May"] = 31</code></td>
<td></td>
</tr>

<tr>
  <td>Length of a dictionary</td>
  <td><code>LEN(<em>identifier</em>)</code></td>
  <td><code>LEN(months)</code></td>
<td>Returns the number of key-value pairs stored in the dictionary.</td>
</tr>

<tr>
  <td>Check that a key exists in a dictionary</td>
  <td><code><em>identifier</em>.CONTAINS(<em>key</em>)</code></td>
  <td>
    <code>months.CONTAINS("January")</code>
  </td>
<td>This would return <code>True</code></td>
</tr>

<tr>
  <td>Remove a key-value pair</td>
  <td><code><em>identifier</em>.REMOVE(<em>key</em>)</code></td>
  <td><code>months.REMOVE("April")</code></td>
  <td>Removes the key and associated value.</td>
</tr>
</tbody>
</table>

# 4.15 Records

<table>
<thead>
<tr>
  <th style="width:20%">Concept / construct</th>
  <th style="width:30%">Pseudocode</th>
  <th style="width:30%">Example</th>
  <th style="width:20%">Notes</th>
  </tr>
</thead>
<tbody>
<tr>
  <td>Define record structure</td>
  <td><code><em>RecordName</em> = RECORD<br>
    &nbsp;&nbsp;<em>attribute: DataType</em> <br>
ENDRECORD</code></td>
  <td><code>PlayerRecord = RECORD<br>
    &nbsp;&nbsp;id: Integer <br>
    &nbsp;&nbsp;name: String<br>
ENDRECORD</code>
</td>
  <td>Identifier for the name of the record will use PascalCase. Attribute identifiers should use snake_case.</td>
</tr>

<tr>
  <td>Create an instance of a record</td>
  <td><code><em>record_identifier = RecordName</em></code></td>
  <td><code>player1 = PlayerRecord</code></td>
  <td></td>
</tr>

<tr>
  <td>Retrieve a value of an attribute</td>
  <td><code><em>record_identifier.attribute</em></code></td>
  <td><code>PRINT(player1.id)</code></td>
  <td></td>
</tr>

<tr>
  <td>Set the value of an attribute</td>
  <td><code><em>record_identifier.attribute = value</em></code></td>
  <td><code>player1.id = 1</code></td>
  <td></td>
</tr>
</tbody>
</table>

# 4.16 Object-oriented programming

<table>
<thead>
<tr>
<th style="width:20%">Concept / construct</th>
<th style="width:30%">Pseudocode</th>
<th style="width:30%">Example</th>
<th style="width:20%">Notes</th>
</tr>
</thead>
<tbody>
<tr>
	<td>Define a class</td>
	<td><code>CLASS <em>identifier</em><br>
   &nbsp;&nbsp;<em>attributes</em><br>
   &nbsp;&nbsp;<em>methods</em><br>
	ENDCLASS</code></td>
	<td><code>CLASS Staff<br>
   &nbsp;&nbsp;<em>attributes</em><br>
   &nbsp;&nbsp;<em>methods</em><br>
	ENDCLASS</code></td>
    <td>Identifier names must begin with a capital. Identifier names comprising more than one word use PascalCase, eg MotorBoat.</td>
</tr>

<tr>
	<td>Access modifiers</td>
	<td><code>PUBLIC<br>
	PRIVATE<br>
	PROTECTED
	</code></td>
	<td><code>PRIVATE name: String<br><br>
	PROTECTED room_num: Integer<br><br>
	PUBLIC FUNCTION get_name()<br>
	&nbsp;&nbsp;RETURN name<br>
	ENDFUNCTION</code></td>
    <td>An attribute or method can be public (accessible outside of the class), private (accessible within the class), or protected (accessible by a subclass).</td>
</tr>

<tr>
	<td>Define an attribute</td>
	<td><code><em>access identifier: data_type</em></code></td>
	<td><code>PRIVATE name: String<br><br>
	PRIVATE employed: Boolean</code></td>
    <td>Attributes are usually private so that they cannot be accessed directly from outside the class.</td>
</tr>

<tr>
	<td>Constructor method</td>
	<td><code>PUBLIC PROCEDURE <em>ClassName</em>(<em>parameters</em>)<br>
   &nbsp;&nbsp;...<br>
ENDPROCEDURE</code></td>
	<td><code>PUBLIC PROCEDURE Staff(given_name)<br>
    &nbsp;&nbsp;name = given_name<br>
    &nbsp;&nbsp;employed = True<br>
ENDPROCEDURE</code></td>
    <td><b>Constructor identifier</b> is the same as the <b>Class identifier</b> (and capitalisation is the same).</td>
</tr>

<tr>
	<td>Instantiation</td>
	<td><code><em>instance_name</em> = NEW <em>ClassName</em>(<em>parameters</em>)</code></td>
	<td><code>ray = NEW Staff("Ray Gauld")</code></td>
    <td>Use the NEW keyword followed by the class identifier.</td>
</tr>

<tr>
	<td>Define a method</td>
	<td><code><em>access</em> PROCEDURE <em>identifier</em>(<em>parameters</em>)<br>
   &nbsp;&nbsp;...<br>
    ENDPROCEDURE</code></td>
	<td><code>PUBLIC PROCEDURE set_employed(is_employed)<br>
    &nbsp;&nbsp;employed = is_employed<br>
	ENDPROCEDURE</code></td>
    <td>The same as defining a procedure or function but starting with the access modifier.</td>
</tr>

<tr>
	<td>Call a method</td>
	<td><code><em>instance_name</em>.<em>method_name</em>(<em>parameters</em>)</code></td>
	<td><code>ray.set_employed(False)</code></td>
    <td>Use dot notation to call a method of an object.</td>
</tr>

<tr>
	<td>Access a public or protected attribute</td>
	<td><code><em>instance_name.attribute_name</em></code></td>
	<td><code>PRINT(ray.room_num)</code></td>
    <td>Usually you would use a getter or setter method to access an attribute from another class.</td>
</tr>

<tr>
	<td>Creating a subclass</td>
	<td><code>CLASS <em>identifier</em> EXTENDS <em>identifier</em><br>
   &nbsp;&nbsp;<em>attributes</em><br>
   &nbsp;&nbsp;<em>methods</em><br>
ENDCLASS</code></td>
	<td><code>CLASS Technician EXTENDS Staff<br>
   &nbsp;&nbsp;<em>attributes</em><br>
   &nbsp;&nbsp;<em>methods</em><br>
ENDCLASS</code></td>
    <td>The identifier of the parent class is specified after the EXTENDS keyword.</td>
</tr>

<tr>
	<td>Calling constructor of superclass</td>
	<td><code>SUPER(<em>parameters</em>)<br><br>
    E.g.<br>
	PUBLIC PROCEDURE <em>ClassName</em>(<em>parameters</em>)<br>
   &nbsp;&nbsp;SUPER(<em>parameters</em>)<br>
	ENDPROCEDURE</code></td>
	<td><code>SUPER(given_name)<br><br>
    E.g.<br>
	PUBLIC PROCEDURE Technician(given_name, has_lab_access)<br>
  	&nbsp;&nbsp;SUPER(given_name)<br>
  	&nbsp;&nbsp;lab_access = has_lab_access<br>
	ENDPROCEDURE</code></td>
    <td>Calls the constructor of the parent class from within the constructor. Parameters are those required by the superclass.</td>
</tr>
</tbody>
</table>

# 4.17 Other

## ASCII character conversion

<table>
<thead>
<tr>
  <th style="width:20%">Concept / construct</th>
  <th style="width:30%">Pseudocode</th>
  <th style="width:30%">Example</th>
  <th style="width:20%">Notes</th>
  </tr>
</thead>
<tbody>
<tr>
  <td>Char to ASCII</td>
  <td><code>ASC(<em>char</em>)</code></td>
  <td><code>ASC("A")</code></td>
  <td>Returns 65</td>
</tr>


<tr>
  <td>ASCII to char</td>
  <td><code>CHR(<em>ascii_code</em>)</code></td>
  <td><code>CHR(101)</code></td>
  <td>Returns "e"</td>
</tr>

</tbody>
</table>

## Random numbers

<table>
<thead>
<tr>
  <th style="width:20%">Concept / construct</th>
  <th style="width:30%">Pseudocode</th>
  <th style="width:30%">Example</th>
  <th style="width:20%">Notes</th>
  </tr>
</thead>
<tbody>
<tr>
  <td>Random integer within a range</td>
  <td><code>RANDOM_INT(<em>low, high</em>)</code></td>
  <td><code>RANDOM_INT(1,100)</code></td>
  <td>Generates a random integer between 1 and 100 inclusive</td>
</tr>
</tbody>


</table>

# Exemplar code on Ada CS

The following pseudocode is from our Ada Computer Science content page on the [binary search algorithm (recursive)](https://adacomputerscience.org/concepts/search_binary?topic=searching#algorithm_recursive), which includes a detailed explanation of the algorithm.

```
FUNCTION binary_search_recursive(items, search_item, first, last)

    // Base case for recursion: The recursion will stop when the
    // index of the first item is greater than the index of last
    IF first > last THEN
        RETURN -1 // Return -1 if the search item is not found

    // Recursively call the function
    ELSE
        // Find the midpoint position (in the middle of the range)
        midpoint = (first + last) DIV 2

        // Compare the item at the midpoint to the search item
        IF items[midpoint] = search_item THEN
            // If the item has been found, return the midpoint position
            RETURN midpoint

        // Check if the item at the midpoint is less than the search item
        ELSEIF search_item > items[midpoint] THEN
            // Focus on the items after the midpoint
            first = midpoint + 1
            RETURN binary_search(items, search_item, first, last)

        // Otherwise the item at the midpoint is greater than the search item
        ELSE
            // Focus on the items before the midpoint
            last = midpoint - 1
            RETURN binary_search(items, search_item, first, last)
        ENDIF
    ENDIF
ENDFUNCTION
```

# Pseudocode conventions

We have published a full set of [pseudocode conventions](https://adacomputerscience.org/concepts/ada_pseudocode) which are used throughout the Ada Computer Science platform.