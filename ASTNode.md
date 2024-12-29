## What is an AST?
An Abstract Syntax Tree (AST) is a way to represent the structure of code in a tree-like form. Each node in this tree represents a part of the program

## What Does This Class Do?
store information about a node.
* name : The name of the node (e.g., "MyRect1, MyCircle2 etc.").
* action : The action (e.g., "create")
* shape : The shape (e.g., "circle", "rectangle"). 
* color : The color (e.g., "red", "blue").
Keep track of child nodes using a list called `nested`. This makes it possible to create a tree structure where some nodes have "children."

## Attributes
```
private String name;      // Name of the node (e.g., "MyRect2")
private String action;    // Action of the node (e.g., "create")
private String shape;     // Shape associated with the action (e.g., "circle")
private String color;     // Color associated with the shape (e.g., "red")
private ArrayList<ASTNode> nested;  // A list of child nodes (nested nodes)
```
Each ASTNode can store its own details (name, action, etc).It also has a list (nested) to store child nodes, which makes it a part of a tree.

## Constructors

```
public ASTNode(String name, String action, String shape, String color, ArrayList<ASTNode> nested) {
    this.name = name;
    this.action = action;
    this.shape = shape;
    this.color = color;
    this.nested = nested != null ? nested : new ArrayList<>();
}
```
This lets you create a node with specific details. For example:
1.  You can set the name, action, shape, and color.
2.  You can also pass in child nodes (nested). If no children are provided, it creates an empty list.