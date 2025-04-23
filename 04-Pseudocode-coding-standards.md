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
Length of string | `LEN(string)` | `LEN("apple")` | Returns 5
Convert string to upper case | `UPPER(string)` | `UPPER("apple")` | Returns "APPLE"
Convert string to lower case | `LOWER(string)` | `LOWER("APPLE")` | Returns "apple"
Split a string into an array based on a given separator | `SPLIT(string, character)` | `SPLIT("Artist,Title,Duration", ",")` | Returns ["Artist", "Title", "Duration"]
Return a substring from the original string | `MID(string, startIndex, numberOfCharacters)` | `my_string = "My apple pie" MID(my_string, 3, 5)` | Returns "apple"
Return the left characters from a string | `LEFT(string, numberOfCharacters)` | `my_string = "My apple pie" LEFT(my_string, 2)` | Returns "My"
Return the right characters from a string | `RIGHT(string, numberOfCharacters)` | `my_string = "My apple pie" RIGHT(my_string, 3)` | Returns "pie"
Index of a character in a string | `INDEXOF(string, character)` | `word = "apple" INDEXOF(word, "p")` | Returns the first occurrence of the specified value, in this case 1.
Get the character at a specified location | `identifier[index]` | `word = "apple"word[0]` | Returns "a"
Strip characters from the start and end of a string | `STRIP(string)STRIP(string,chars)` | `STRIP("  Computer Science  ")`<br/>`STRIP("Mr Burrows MSc", "Mr Sc")` | Returns "Computer Science"Returns "Burrows"
Test for a sequence of characters in a string | `CONTAINS(string, substring)` | `CONTAINS("Computer", "omp")` | Returns True
String concatenation | `+` | <pre>size = "big"<br/>my_string = "I am a " + size + " string"</pre> |  

# 4.10 File handling


Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Create a file | <pre>CREATE_FILE(_filename_)</pre> | <pre>CREATE_FILE("example.txt")</pre> |  
Open file for reading | <pre>identifier = OPEN_READ(_filename_)</pre> | <pre>my_file = OPEN_READ("example.txt")</pre> | Function returns a file handle
Open file for writing (overwrite) | <pre>_identifier_ = OPEN_WRITE(_filename_)</pre> | <pre>my_file = OPEN_WRITE("notes.txt")</pre> | Function returns a file handle
Open file for writing (append) | <pre>_identifier_ = OPEN_APPEND(_filename_)</pre> | <pre>my_file = OPEN_APPEND("notes.txt")</pre> | Function returns a file handle
Read a line from a file | <pre>_identifier_ = file_handle.READ_LINE()</pre> | <pre>data_line = my_file.READ_LINE()</pre> |
Read all lines from a file | <pre>_identifier_ = file_handle.READ_ALL()</pre> | <pre>data_lines = my_file.READ_ALL()</pre> |
Write single line to a file | <pre>file_handle.WRITE_LINE(_string_)</pre> | <pre>my_file.WRITE_LINE(data_line)</pre> |  
Write multiple lines to a file | <pre>file_handle.WRITE_ALL(_data_)</pre> | <pre>my_file.WRITE_ALL(data_lines)</pre> |  
Close a file | <pre>file_handle.CLOSE()</pre> | <pre>my_file.CLOSE()</pre> |  
Detect EOF | <pre>file_handle.END_OF_FILE()</pre> | <pre>my_file.END_OF_FILE()</pre> | Returns Boolean

# 4.11 Subroutines

Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Function | <pre>FUNCTION _identifier_(_parameters_)<br/>    _statements_<br/>ENDFUNCTION</pre> | <pre>FUNCTION add_numbers(a, b)<br/>    c = a + b<br/>    RETURN c<br/>ENDFUNCTION</pre> | A function will always return a value. Function names will be in lower case with words linked by underscores.
Procedure | <pre>PROCEDURE _identifier_(_parameters_)<br/>    _statements_<br/>ENDPROCEDURE</pre> | <pre>PROCEDURE multiply_numbers(a, b)<br/>    c = a * b<br/>    PRINT(c)<br/>ENDPROCEDURE</pre> | A procedure will **not** return a value. Procedure names will be in lower case with words linked by underscores.
Call a subroutine | <pre>_identifier_(_parameters_)</pre> | <pre>multiply_numbers(2, 3)</pre> |  
Call a function and store the return value | <pre>return_value = _identifier_(_parameters_)</pre> | <pre>total = add_numbers(3, 4)</pre> | Assumes a single return value (a tuple will be specified where multiple values need to be returned).
Explicitly passing parameters by value / by reference | <pre>PROCEDURE identifier(x:BYVAL, y:BYREF)<br/>    _statements_<br/>ENDPROCEDURE</pre> | <pre>PROCEDURE find(item:BYVAL, mylist:BYREF)<br/>    PRINT(item)<br/>    PRINT(mylist)<br/>ENDPROCEDURE</pre> | Unless explicitly stated, simple variables are assumed to be passed by value; arrays and objects are assumed to be passed by reference.

# 4.12 Arrays

Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Declaration without initialisation | <pre>ARRAY identifier[size]<br/>ARRAY identifier[size,size]</pre> | <pre>ARRAY animals[2]<br/>ARRAY board[3,2]</pre> | For arrays with more dimensions (e.g. a 3D array), continue with the same syntax pattern.
Declaration with initialisation | <pre>ARRAY identifier = [item1,item2]<br/>ARRAY identifier = [<br/>    [item1,item2],<br/>    [item3,item4],<br/>    [item5,item6]<br/>]</pre> | <pre>ARRAY animals = ["Dog","Cow"]<br/>ARRAY board = [<br/>    ["a","b"],<br/>    ["c","d"],<br/>    ["e","f"]<br/>]</pre> |  
Access an item | <pre>identifier[index]<br/>identifier[index,index]</pre> | <pre>animals[0]<br/>board[0,1]</pre> | Arrays are zero indexed.
Update an element | <pre>identifier[index] = item<br/>identifier[index,index] = item</pre> | <pre>animals[0] = "Sheep"<br/>board[0,1] = "pawn"</pre> |  
Length of an array | <pre>LEN(identifier)</pre> | <pre>LEN(animals)</pre> | Returns the total number of slots in the array.
Check for a value in an array | <pre>identifier.CONTAINS(value)</pre> | <pre>animals = ["Dog","Cow"]<br/>animals.CONTAINS("Cow")</pre> | This would return True
Remove a value at a given index | <pre>identifier.REMOVE(index)</pre> | <pre>animals = ["Dog","Cow"]<br/>animals.REMOVE(0)</pre> | The array would be:<br/>`["","Cow"]`

# 4.13 Lists

Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Declaration without initialisation | <pre>LIST _identifier_ = []<br/>LIST _identifier_ = [][]</pre> | <pre>LIST animals = []<br/>LIST board = [][] | For lists with more dimensions (e.g. a 3D list), continue with the same syntax pattern.
Declaration with initialisation | <pre>LIST _identifier_ = [_item1_,_item2_]<br/> LIST _identifier_ = [<br/>    [_item1_,_item2_],<br/>    [_item3_,_item4_],<br/>    [_item5_,_item6_]<br/>]</pre> | <pre>LIST animals = ["Dog","Cow"]<br/>LIST board = [<br/>    ["a","b"],<br/>    ["c","d"],<br/>    ["e","f"]<br/>] |  
Access an item | <pre>_identifier_[_index_]<br/>_identifier_[_index_,_index_]</pre> | <pre>animals[0]<br/>board[0,1]</pre> | Lists are zero _index_ed.
Update an element | <pre>_identifier_[_index_] = item<br/>_identifier_[_index_,_index_] = item</pre> | <pre>animals[0] = "Sheep"<br/>board[0,1] = "pawn"</pre> |  
Length of a list | <pre>LEN(_identifier_)</pre> | <pre>LEN(animals)</pre> | Returns the number of items stored in the list.
Append an item to the end of a list | <pre>_identifier_.APPEND(_value_)</pre> | <pre>animals = ["Dog","Cow"]<br/>animals.APPEND("Horse")</pre> | The list would be:["Dog","Cow", "Horse"]
Insert an item at a specified _index_ | <pre>_identifier_.INSERT(_index_, _value_)</pre> | <pre>animals = ["Dog","Cow"]<br/>animals.INSERT(1, "Duck")</pre> | The list would be:["Dog","Duck", "Cow"]
Check for a _value_ in a list | <pre>_identifier_.CONTAINS(_value_)</pre> | <pre>animals = ["Dog","Cow"]<br/>animals.CONTAINS("Cow")</pre> | This would return True
Remove a _value_ at a given _index_ | <pre>_identifier_.REMOVE(_index_)</pre> | <pre>animals = ["Dog","Cow"]<br/>animals.REMOVE(0)</pre> | The list would be:["Cow"]
Pop the last item from the list | <pre>_identifier_.POP(_index_)</pre> | <pre>last_item = animals.POP()</pre> | Removes the last item and returns the popped _value_.


# 4.14 Dictionaries

Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Declaration without initialisation | <pre>DICTIONARY _identifier_ = {}</pre> | <pre>DICTIONARY months = {}</pre> |  
Declaration with initialisation | <pre>DICTIONARY _identifier_ = {<br/>    key1 : value1,<br/>    key2 : value2,<br/>    key3 : value3<br/>}</pre> | <pre>DICTIONARY months = {<br/>    "January" : 31,<br/>    "February" : 28,<br/>    "March" : 31,<br/>    "April" : 30<br/>}</pre> |  
Retrieve a value associated with a key | <pre>_identifier__[key]_</pre> | <pre>days_in_march = months["March"]</pre> | This will return the value 31 from the key "March".
Update a value associated with a key | <pre>_identifier__[key]_ = value</pre> | <pre>months["February"] = 29</pre> |  
Insert a new key-value pair | <pre>_identifier__[key]_ = value</pre> | <pre>months["May"] = 31</pre> |  
Length of a dictionary | <pre>LEN(_identifier_)</pre> | <pre>LEN(months)</pre> | Returns the number of key-value pairs stored in the dictionary.
Check that a key exists in a dictionary | <pre>_identifier_.CONTAINS_(key)_</pre> | <pre>months.CONTAINS("January")</pre> | This would return True
Remove a key-value pair | <pre>_identifier_.REMOVE_(key)_</pre> | <pre>months.REMOVE("April")</pre> | Removes the key and associated value.

# 4.15 Records


Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Define record structure | <pre>_RecordName_ = RECORD<br/>    _attribute_: _DataType_<br/>ENDRECORD</pre> | <pre>PlayerRecord = RECORD<br/>    id: Integer<br/>    name: String<br/>ENDRECORD</pre> | Identifier for the name of the record will use PascalCase. Attribute identifiers should use snake_case.
Create an instance of a record | <pre>_record_identifier_ = RecordName | <pre>player1 = PlayerRecord</pre> |  
Retrieve a value of an attribute | <pre>_record_identifier_._attribute_ | <pre>PRINT(player1.id)</pre> |  
Set the value of an attribute | <pre>_record_identifier_._attribute_ = value | <pre>player1.id = 1</pre> |  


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