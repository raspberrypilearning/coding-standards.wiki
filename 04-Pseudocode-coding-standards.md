# 4.1 Variables, constants, and assignment
<table>
<thead>
  <tr>
    <th style="width:20%">Concept / construct</th>
    <th style="width:40%">Pseudocode</th>
    <th style="width:40%">Example</th>
  </tr>
 </thead>
 <tbody>
  <tr>
    <td>Constant</td>
    <td><code>MY_CONSTANT</code></td>
    <td><code>BIRTH_YEAR</code></td>
  </tr>
  <tr>
    <td>Variable</td>
    <td><code>my_variable</code></td>
    <td><code>user_name</code></td>
  </tr>
  <tr>
    <td>Global variable</td>
    <td><code>GLOBAL my_variable</code></td>
    <td><code>GLOBAL score</code></td>
  </tr>
  <tr>
    <td>Assignment operator</td>
    <td><code>=</code></td>
    <td><code>user_name = "Biffo"</code></td>
  </tr>
</tbody>
</table>


A variable is declared the first time a value is assigned. It assumes the data type of the value it is given. Variables declared inside a function or procedure are local to that subroutine.

# 4.2 Data types and casting

<table>
<thead>
<tr>
<th style="width:20%">Concept / construct</th>
<th style="width:40%">Pseudocode</th>
<th style="width:40%">Example</th>
</tr>
</thead>
<tbody>
<tr>
<td>String</td>
<td>Double quotes</td>
<td><code>user_name = "Bobi"</td>
</tr>
<tr>
<td>Integer</td>
<td>Whole number, positive or negative</td>
<td><code>score = 230</td>
</tr>
<tr>
<td>Float</td>
<td>Real number, positive or negative</td>
<td><code>temperature = -23.4</td>
</tr>
<tr>
<td>Datetime</td>
<td>Represents dates and times</td>
<td><code>midnight = STR_TO_TIME("00:00", "HH:mm")</td>
</tr>
<tr>
<td>Boolean values</td>
<td><code>True, False</code></td>
<td><code>found = False</code></td>
</tr>
<tr>
<td>Null values</td>
<td><code>Null</code></td>
<td><code>this_node.next = Null</code></td>
</tr>
<tr>
<td>Cast to string</td>
<td><code>STR()</code></td>
<td><code>STR(age)</code></td>
</tr>
<tr>
<td>Cast to integer</td>
<td><code>INT()</code></td>
<td><code>INT("5")</code></td>
</tr>
<tr>
<td>Cast to float</td>
<td><code>FLOAT()</code></td>
<td><code>FLOAT("5.2")</code></td>
</tr>
<tr>
<td>Cast to date</td>
<td><code>STR_TO_DATE(<i>string</i>, <i>format</i>)</code></td>
<td><code>STR_TO_DATE("1/1/2022", "dd MMM yyyy")</code><br>
Formats date as: <code>01 Jan 2022</code></td>
</tr>
<tr>
<td>Cast to time</td>
<td><code>STR_TO_TIME(<i>string</i>, <i>format</i>)</code></td>
<td><code>STR_TO_TIME("11:25:40", "HH:mm")</code><br>
Formats time as: <code>11:25</code></td>
</tr>
</tbody>
</table>

# 4.3 Operators

## Arithmetic operators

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
<td>Plus, minus, multiply, divide</td>
<td><code>+, -, *, /</code></td>
<td><code>3 * 4</code></td>
<td></td>
</tr>
<tr>
<td>Exponentiation</td>
<td><code>**</code></td>
<td><code>2 ** 3</code></td>
<td>Result is 8</td>
</tr>
<tr>
<td>Modulo (remainder)</td>
<td><code>MOD</code></td>
<td><code>7 MOD 2</code></td>
<td>Result is 1</td>
</tr>
<tr>
<td>Integer / floor division</td>
<td><code>DIV</code></td>
<td><code>7 DIV 2</code></td>
<td>Result is 3</td>
</tr>
</tbody>
</table>

## Binary shift operators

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
<tr>
<td>Binary left shift</td>
<td><code><<</code></td>
<td><code>001 << 1</code></td>
<td>Result is 010</td>
</tr>
<tr>
<td>Binary right shift</td>
<td><code>>></code></td>
<td><code>110 >> 1</code></td>
<td>Result is 011</td>
</tr>
</tbody>
</table>

## Comparison operators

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
<td>Equal to</td>
<td><code>==</code></td>
<td><code>score == 10</code></td>
<td>If score is 5,<br>returns False</td>
</tr>
<tr>
<td>Not equal to</td>
<td><code>!=</code></td>
<td><code>score != 6</code></td>
<td>If score is 5,<br>returns True</td>
</tr>
<tr>
<td>Greater than</td>
<td><code>></code></td>
<td><code>score > 7</code></td>
<td>If score is 5,<br>returns False</td>
</tr>
<tr>
<td>Greater than or equal to</td>
<td><code>>=</code></td>
<td><code>score >= 5</code></td>
<td>If score is 5,<br>returns True</td>
</tr>
<tr>
<td>Less than</td>
<td><code><</code></td>
<td><code>score < 9</code></td>
<td>If score is 5,<br>returns True</td>
</tr>
<tr>
<td>Less than or equal to</td>
<td><code><=</code></td>
<td><code>score <= 4</code></td>
<td>If score is 5,<br>returns False</td>
</tr>
</tbody>
</table>

## Logical operators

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
<td>and</td>
<td><code>AND</code></td>
<td><code>score == 5 AND attempts < 5</code></td>
<td>If score is 5 and attempts is 3,<br>returns True</td>
</tr>

<tr>
<td>or</td>
<td><code>OR</code></td>
<td><code>score == 5 OR attempts < 5</code></td>
<td>If score is 6 and attempts is 3,<br>returns True</td>
</tr>

<tr>
<td>not</td>
<td><code>NOT</code></td>
<td><code>IF NOT already_guessed</code></td>
<td>If already_guessed is False,<br>returns True</td>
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