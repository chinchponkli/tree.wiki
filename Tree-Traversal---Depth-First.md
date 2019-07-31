DFS can be used to traverse trees. The three DFS algorithms are:

1. preorder
2. inorder
3. postorder

Consider the tree below:

            1     
          /   \
        2       3
      /       /   \
    4       5       6 

Preorder traversal is: `1 2 4 3 5 6`

Inorder traversal is: `4 2 1 5 3 6`

Postorder traversal is: `4 2 5 6 3 1`

Please note that root is first element in preorder and last in postorder.

Below are the python implementation of the three traversals:

```python
def preorder(root):
    if root:
        print root.data,
        preorder(root.left)
        preorder(root.right)

def inorder(root):
    if root:
        inorder(root.left)
        print root.data,
        inorder(root.right)

def postorder(root):
    if root:
        postorder(root.left)
        postorder(root.right)
        print root.data,
```

**Time Complexity:** O(n)

**Space complexity:** If we don’t consider size of stack for function calls then O(1) otherwise O(n).