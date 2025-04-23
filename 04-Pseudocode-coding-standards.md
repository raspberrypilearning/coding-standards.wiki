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
For each loop | <pre>FOREACH var IN collection<br/>        statement block<br/> 	NEXT var</pre> | <pre>FOREACH letter IN word<br/>    PRINT(letter)<br/>NEXT letter</pre> | word = "frog"<br/>Prints <br/>f<br/>r<br/>o<br/>g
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

Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Define a class | <pre>CLASS _identifier_<br/>    _attributes_<br/>    _methods_<br/>ENDCLASS</pre> | needs example | Identifier names must begin with a capital. Identifier names comprising more than one word use PascalCase, eg MotorBoat.
Access modifiers | <pre>PUBLIC<br/>PRIVATE<br/>PROTECTED</pre> | <pre>PRIVATE name: String<br/>PROTECTED room_num: Integer<br/>PUBLIC FUNCTION get_name()<br/>RETURN name<br/>ENDFUNCTION</pre> | An attribute or method can be public (accessible outside of the class), private (accessible within the class), or protected (accessible by a subclass).
Define an attribute | <pre>access _identifier_: _data_type_</pre> | <pre>PRIVATE name: String<br/>PRIVATE employed: Boolean</pre> | Attributes are usually private so that they cannot be accessed directly from outside the class.
Constructor method | <pre>PUBLIC PROCEDURE _ClassName_(_parameters_)<br/>    _statements_<br/>ENDPROCEDURE</pre> | <pre>PUBLIC PROCEDURE Staff(given_name)<br/>    name = given_name<br/>    employed = True<br/>ENDPROCEDURE</pre> | Constructor identifier is the same as the Class identifier (and capitalisation is the same).
Instantiation | <pre>instance_name = NEW _ClassName_(_parameters_)</pre> | <pre>ray = NEW Staff("Ray Gauld")</pre> | Use the NEW keyword followed by the class identifier.
Define a method | <pre>access PROCEDURE _identifier_(_parameters_)<br/>    _statements_<br/>ENDPROCEDURE</pre> | <pre>PUBLIC PROCEDURE set_employed(is_employed)<br/>    employed = is_employed<br/>ENNDPROCEDURE</pre> | The same as defining a procedure or function but starting with the access modifier.
Call a method | <pre>_instance_name_._method_name_(_parameters_)</pre> | <pre>ray.set_employed(False)</pre> | Use dot notation to call a method of an object.
Access a public or protected attribute | <pre>_instance_name_._attribute_name_ | <pre>PRINT(ray.room_num)</pre> | Usually you would use a getter or setter method to access an attribute from another class.
Creating a subclass | <pre>CLASS _identifier_ EXTENDS _identifier_<br/>    _attributes_<br/>    methods<br/>ENDCLASS</pre> | <pre>CLASS Technician EXTENDS Staff<br/>    attributes<br/>    methods<br/>ENDCLASS</pre> | The identifier of the parent class is specified after the EXTENDS keyword.
Calling constructor of superclass | <pre>PUBLIC PROCEDURE _ClassName_(_parameters_)<br/>    SUPER(_parameters_)<br/>ENDPROCEDURE</pre> | <pre>PUBLIC PROCEDURE Technician(given_name, has_lab_access)<br/>   	SUPER(given_name)<br/>   	lab_access = has_lab_access<br/>ENDPROCEDURE</pre> | Calls the constructor of the parent class from within the constructor. Parameters are those required by the superclass.

# 4.17 Other

## ASCII character conversion


Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Char to ASCII | <pre>ASC(_char_)</pre> | `ASC("A")` | Returns 65
ASCII to char | <pre>CHR(_ascii_code_)</pre> | `CHR(101)` | Returns "e"


## Random numbers

Concept / construct | Pseudocode | Example | Notes
-- | -- | -- | --
Random integer within a range | <pre>RANDOM_INT(_low_, _high_)</pre> | `RANDOM_INT(1,100)` | Generates a random integer between 1 and 100 inclusive