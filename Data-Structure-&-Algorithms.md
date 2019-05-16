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
- Linked List
  - Single chain of nodes
  - Head Pointer
  - Tail Pointer
  - Operations: Add, Remove, Find, Enumerate
- Doubly Linked List