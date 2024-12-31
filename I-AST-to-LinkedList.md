## Purpose of the class
This class provides functionality to convert an Abstract Syntax Tree (AST) into a linked list structure and traverse that list

## What does it do?
It takes an AST (hierarchical tree structure) and flattens it into a linked list structure while preserving parent-child relationships. The linked list is built using a custom node class called MainNode, which holds information about each node and links it to the next node in the list.

## Methods of the Class
```
public static MainNode makeList(ASTNode ast) {
    AtomicInteger counter = new AtomicInteger(1); // Counter for unique IDs

    // Create the head node (root of the list)
    MainNode head = new MainNode(
            0, // Parent ID for the root node is 0 (no parent)
            counter.getAndIncrement(), // Unique self ID
            ast.getName(),
            ast.getAction(),
            ast.getShape(),
            ast.getColor(),
            null
    );

    // Helper method to add children nodes recursively
    addChildren(head, ast, counter);

    return head; // Return the head of the linked list
}
```
## Explanation
* counter is used to generate unique IDs for each node.
* head is the first node in the linked list (root node), created using information from the ASTNode (e.g., name, action, shape, color).
* After creating the root node, the addChildren() method is called to add child nodes and build the rest of the list.
* Finally, it returns the head node, which is the starting point of the linked list.
