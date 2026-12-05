# Report

Fill in every section, then submit this file with your code. Keep the whole report to one or two pages.

## Group members and contributions

| Name | Student number | Code they wrote | What they tested or reviewed |
|:--|:--|:--|:--|
|Gurbaj Dhillon|301571820|MinHeap.java, WaitlistEntry.java|Tested outputs for size, isEmpty, add, peek, removeMin, toSortedList, siftUp, siftDown, grow and compareTo|
| Alexander Dyatchenko| 301642488| HashTable.java, Registrar.java| output for cases affected by HashTable.java and Registrar.java and some custom cases|
| Omar Elemary | 301637964 | AVLTree.java | Tested put, get, containsKey, remove, valuesInOrder, valuesInRange, and all four AVL rotation cases. |


## Running times

Give each running time in Big-O. For the data structures, *n* is the number of items stored. For `enroll` and `drop`, use *c* for the number of courses and *w* for the number of students on that course's waitlist.

| Operation | Running time |
|:--|:--|
| `AVLTree.put` | O(log n) |
| `AVLTree.get` | O(log n) |
| `AVLTree.containsKey` | O(log n) |
| `AVLTree.valuesInOrder` | O(n) |
| `AVLTree.valuesInRange` | O(n) worst case |
| `MinHeap.add` |O(log n)|
| `MinHeap.removeMin` |O(log n)|
| `MinHeap.peek` |O(1)|
| `MinHeap.toSortedList` |O(n log n)|
| `HashTable.put` | O(1) on average|
| `HashTable.get` | O(1) on average|
| `HashTable.remove` | O(1) on average|
| `HashTable.get`  | O(1) on average|
| `Registrar.enroll` | O(log(c) + log(w))|
| `Registrar.drop` | O(log(c) + log(w))|

## 3. Design questions

Answer each question in two to four sentences.

1. The catalog is an AVL tree, but the students are kept in a hash table. Why is each one the better choice for its job? Name one thing the `courses` command does that a hash table could not do efficiently.
   The catalog uses an AVL tree because courses need to be stored in sorted order while supporting efficient searches in O(log n). A hash table is better for storing students because it provides O(1) average lookup time using student IDs. The `courses` command can display courses in sorted order in O(n) using an AVL    tree, while a hash table would require additional sorting.

2. `data/catalog.txt` lists the courses in sorted order. What height would a plain (unbalanced) binary search tree have after loading it? What height does your AVL tree have (run `stats`)? Why does the difference matter for `enroll`?

  In catalog.txt 26 courses are listed in sorted order so a plain unbalanced BST would make one long chain of height 25. Our AVL tree has a height of 4. This difference matters because enroll looks up courses using catalog.get. The time complexity of catalog.get depends on the tree's height, which with the AVL tree is O(log(c)), but with the plain unbalanced BST is O(c).
   
3. Each course keeps its waitlist in a heap and also in a hash table (`waitlisted`). What does each of the two do efficiently that the other cannot?
   
   The heap finds the next student to promote fast. peek reads the highest priority entry in O(1) and removeMin takes it out in O(log n), so drop can fill the free seat quickly. A heap can't look up a particular student efficiently. The hash table checks in O(1) on average whether a given student is already waitlisted, but it has no order, so finding the highest-priority student would mean scanning every entry in O(n).

## 4. Testing and known problems

- What did you test beyond `SampleTests` and the demo? Describe at least three specific cases.
  
For testing MinHeap.java, we added duplicate values (5, 5, 5, 1, 1) and called removeMin until the heap was empty. The values came out as 1, 1, 5, 5, 5 and size() dropped by one each time. We then called peek and removeMin on a new heap and on a heap we had just emptied. Both threw NoSuchElementException. To test grow, we added 20 items, more than the starting capacity of 8, and toSortedList returned all 20 in increasing order. We also called add(null), and it threw IllegalArgumentException.

For WaitlistEntry.java, we built three entries with the credits from the demo. Sofia with 90, Omar with 33 and Ethan with 30, compareTo ranked them in that order. We built two entries with 30 credits and request numbers 1 and 4 and the entry with request 1 came first. compareTo returned 0 only when both the credits and the request number matched.

For testing HashTable.java we tested removing the first, a middle, and last node of a single chain. We made a key class where its hashCode() returns 16*id so that with 16 buckets, every key lands in bucket 0. In the test we put keys 0 to 4 so the order of the chain was 4, then 3, then 2, then 1, and lastly 0. In 3 separate tables we removed the first key, middle key, and last key. Every time, remove returned the correct value, size() dropped to 4, the removed key was no longer found while the other four keys were still found, and removing the same key again returned null.

For testing AVLTree.java, we inserted duplicate keys and checked that the existing values were updated without increasing the tree size. We also tested searching for keys that did not exist and checked that get returned null and containsKey returned false. Finally, we tested valuesInRange with different boundaries to ensure that only the values within the requested range were returned in sorted order.
  
- Does anything not work, or work only partly? Say so here.


  

## 5. Outside help

Say whether you used AI tools or any other outside help, and how.
