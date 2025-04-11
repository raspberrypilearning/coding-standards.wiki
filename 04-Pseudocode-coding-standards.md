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