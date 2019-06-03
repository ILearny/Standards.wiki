## Data Structure
- Node (value | next-pointer)
- Node Chains (two/more nodes connecting with help of next-pointers)
```
public class Node
{
  public int Value { get; set; }
  public Node Next { get; set; }
}

Node first = new Node { Value = 3 };
Node middle = new Node { Value = 5 };
first.Next = middle;
Node last = new Node { Value = 9 };
middle.Next = last;
```
### Linked List
  - Single chain of nodes
  - Head Pointer
  - Tail Pointer
  - Operations: Add, Remove, Find, Enumerate
    - If there is only one item in the list, then both head and tail pointers will point to single node
    - Adding: Will update the head/tail pointer and the corresponding next-pointer (in case of array there will be 
performance impacts ex: adding a new value at the beginning will have to shift all the other values by one step)
- Doubly Linked List: .Net's linked list is [Doubly Linked List](https://github.com/microsoft/referencesource/blob/master/System/compmod/system/collections/generic/linkedlist.cs)

### Stack (LIFO)
- Push & Pop
- [Linked List Implementation of stack](https://github.com/ILearny/Standards/blob/master/DataStructure/Stack/LinkedListStack.cs)
  - Pros: No hard size limit. No bounds check (as in case of array)
  - Cons: memory allocation push, per node memory overhead, performance issues
- [Array Implementation of stack](https://github.com/ILearny/Standards/blob/master/DataStructure/Stack/ArrayStack.cs)
- Always best to use the Stack that comes in the framework ( [C# Stack](https://github.com/microsoft/referencesource/blob/master/mscorlib/system/collections/stack.cs) - stores in array)
- Stack Usages: 
  - Undo operation
  - compiler's syntax check for matching braces is implemented by using stack
  - During Function Calls because it Follows A LIFO Structure
  - Back/Forward stacks on browsers

### Queue (FIFO)
- Enqueue & Dequeue
- [Linked List Implementation of Queue]
(https://github.com/ILearny/Standards/blob/master/DataStructure/Queue/LinkedListQueue.cs)
- [Array Implementation of Queue](https://github.com/ILearny/Standards/blob/master/DataStructure/Queue/ArrayQueue.cs)
- **Priority Queue**
  - Same as Queue but an item can be added anywhere based on the priority of the item that is being added

### Binary Tree
- A tree structure with only two children
```
Find(Node current, Data value){
  if(current == null) return null;
  if(current.Value == value) return current;
  if(value < current.Value) return find(current.Left, value);
  return Find(current.Right, value);
}
// starts with Find(RootNode, value)
```
- Traversal
  - PreOrder: Process Node -> Visit Left Node -> Visit Right Node (recurring)
  - InOrder: Visit Left Node -> Process Node -> Visit Right Node (recurring) - processed based on sorted order
  - PostOrder: Visit Left -> Visit Right -> Process Node (recurring)
  - Tree traversals (post/pre) - compliers use trees for traversal - consider tree as dependency graph and child should be processed before parent (which is not the case in In-Order)
- [Binary Tree Implemenration](https://github.com/ILearny/Standards/blob/master/DataStructure/BinaryTree/BinaryTree.cs)
- Binary Tree in .Net has default Enumerator as In-Order

### Hash Table
- Key/Value, key is hashed
- Performance: hashing should be efficient since it is involved in all operations get/save.
- Types if Hashing Ex: Additive, Folding, CRC32, MD5, SHA-2 etc...
- [Linked List Implementation](https://github.com/ILearny/Standards/blob/master/DataStructure/HashTable/LinkedListHashTable.cs)

## Algorithms
### Sorting
- Bubble Sort
  - Compare each array item to it's right neighbor
  - If the right neighbor is smaller then swap right and left
  - Repeat for the remaining array items
  - Perform subsequent passes until no swaps are performed
  -  Results
    - for sorting "n" values n*n operations are required (worst and Average case) | "n" operations (best case)
    - Space (n) is required. No additional space since it is done on the array(data) provided
- Insertion Sort
  - Sorts each item in the array as they are encountered
  - Current item works from left to right. Everything left of the item is known to be sorted. Right is unsorted
  - The current item is "inserted" into place within the sorted section
  -  Results
    - for sorting "n" values n*n (Big-O n square) operations are required (worst and Average case) | "n" operations (best case)
    - Space (n) is required. No additional space since it is done on the array(data) provided
- Selection Sort
- Merge Sort
- Quick Sort

### Sources
- [My Own Github](https://github.com/ILearny/Standards/tree/master/DataStructure)