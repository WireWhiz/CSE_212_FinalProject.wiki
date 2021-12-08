In the programming world Linked lists are often joked about as being hard to understand or that knowing how to reverse them is the key to every coding interview, but once you understand them it's really not that difficult.<br>
<br>
Internally a linked list is constructed out of nodes that point to other nodes, and by following the trail between them we create a list-like structure, not unlike the process of geocaching. We don't know where the next node after this one is until we get to the one right before it.<br>
<br>
Most linked lists will allow you to push and pop their last element, as well as insert after an element. Some will also allow you to push and pop from the front. But remember that any operation that does not deal with either the first or last index of the list will take O(n) time.<br>
<br>
Linked lists are most useful when you only ever iterate through it in order, but you have to edit it very often. Data that you need to sort often is often best stored in linked lists, as instead of moving large classes around you can just change pointers.<br>
<br>
There are two forms of linked lists, singly-linked, and doubly-linked. Singly-linked lists have nodes that only store a reference to the next node in the sequence, whereas doubly-linked lists have nodes that store an additional reference to the previous node, allowing you to iterate backward as well as forward.<br>
<br>
## Example
```
# Linked lists are great for when you need to add an arbitrary amount of things to a list
# and you don't know the length. As memory is allocated when needed instead of beforehand.

# This function records every char that's after a pound.
find_after_pound(string)
    output <- linked_list()

    last_was_pound <- False
    FOR c IN string
        IF last_was_pound
            output.push_back(c)
            last_was_pound <- False
        ELSE c = '#'
            last_was_pound <- True

    return output
END
```
## Practice Problems
.1 
