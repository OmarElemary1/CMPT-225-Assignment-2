# Report

Fill in every section, then submit this file with your code. Keep the whole report to one or two pages.

## Group members and contributions

| Name | Student number | Code they wrote | What they tested or reviewed |
|:--|:--|:--|:--|
| | | | |
| Alexander Dyatchenko| 301642488| HashTable.java, Registrar.java| output for cases affected by HashTable.java and Registrar.java and some custom cases|
| | | | |


## Running times

Give each running time in Big-O. For the data structures, *n* is the number of items stored. For `enroll` and `drop`, use *c* for the number of courses and *w* for the number of students on that course's waitlist.

| Operation | Running time |
|:--|:--|
| `AVLTree.put` | |
| `AVLTree.get` | | 
| `AVLTree.containsKey` | |
| `AVLTree.valuesInOrder` | |
| `AVLTree.valuesInRange`| |
| `MinHeap.add` | |
| `MinHeap.removeMin` | |
| `MinHeap.peek` | |
| `MinHeap.toSortedList` | |
| `HashTable.put` | O(1) on average|
| `HashTable.get` | O(1) on average|
| `HashTable.remove` | O(1) on average|
| `HashTable.get`  | O(1) on average|
| `Registrar.enroll` | O(log(c) + log(w))|
| `Registrar.drop` | O(log(c) + log(w))|

## 3. Design questions

Answer each question in two to four sentences.

1. The catalog is an AVL tree, but the students are kept in a hash table. Why is each one the better choice for its job? Name one thing the `courses` command does that a hash table could not do efficiently.

2. `data/catalog.txt` lists the courses in sorted order. What height would a plain (unbalanced) binary search tree have after loading it? What height does your AVL tree have (run `stats`)? Why does the difference matter for `enroll`?

  In catalog.txt 26 courses are listed in sorted order so a plain unbalanced BST would make one long chain of height 25. Our AVL tree has a height of 4. This difference matters because enroll looks up courses using catalog.get. The time complexity of catalog.get depends on the tree's height, which with the AVL tree is O(log(c)), but with the plain unbalanced BST is O(c).
   
3. Each course keeps its waitlist in a heap and also in a hash table (`waitlisted`). What does each of the two do efficiently that the other cannot?
   

## 4. Testing and known problems

- What did you test beyond `SampleTests` and the demo? Describe at least three specific cases.
- Does anything not work, or work only partly? Say so here.

For testing HashTable.java we tested removing the first, a middle, and last node of a single chain. We made a key class where its hashCode() returns 16*id so that with 16 buckets, every key lands in bucket 0. In the test we put keys 0 to 4 so the order of the chain was 4, then 3, then 2, then 1, and lastly 0. In 3 separate tables we removed the first key, middle key, and last key. Every time, remove returned the correct value, size() dropped to 4, the removed key was no longer found while the other four keys were still found, and removing the same key again returned null.
  

## 5. Outside help

Say whether you used AI tools or any other outside help, and how.
