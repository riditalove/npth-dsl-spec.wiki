## Purpose of the class

This code defines a class called MainNode, which is used to represent a node in a linked list-like structure. Each node holds information about:

**Relationships**: Which node is its parent and which node comes next.<br>
**Attributes**: Information like the node's name, action, shape, and color.
This class is designed to be part of a linked list where each node can:

Point to the next node in the list (via the next field).
Track its parent node (via the parentId field).

## Fields
``` 
int parentId;  // The ID of the parent node.
int selfId;    // The unique ID of this node.
String name;   // The name of this node (e.g., "Draw").
String action; // The action this node represents (e.g., "Move").
String shape;  // The shape related to this node (e.g., "Circle").
String color;  // The color of the shape (e.g., "Red").
MainNode next; // A reference to the next node in the list.
```
* `parentId`: Identifies which node is this node's "parent" in a hierarchy.
* `selfId`: Gives a unique number to this node.
* `name`, `action`, `shape`, `color`: Store details about what this node represents.
* `next`: Points to the next node in the list (like a chain link).
