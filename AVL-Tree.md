# Preamble

When completing this assignment, it is important to know the difference between
AVL Trees and standard BSTs. AVL Trees are a variant of BST where:

- **Balancing Is Prioritised**: AVL Trees do not allow for unbalanced trees by
  ensuring that for any given node, the difference in height between the left
  and right subtrees is at most 1.
- **Tree is Self Healing**: When a node is inserted or deleted, an AVL Tree will
  _rotate_ existing nodes around to balance the tree.
- **Searching is Fast**: Unlike other variants of BSTs like Red-Black Trees, AVL
  Trees prioritise fast searching, making them ideal for use when there are a
  lot of reads, but not a lot of insertions or deletes.

For more information, consult the relevant
[Wikipedia](https://en.wikipedia.org/wiki/AVL_tree) or
[GeeksforGeeks](https://www.geeksforgeeks.org/introduction-to-avl-tree/) page on
AVL Trees. For more general information on Binary Search Trees, Chapters 12 and
13 of **Introduction To Algorithms** by Thomas H. Cormen, Charles E. Leiserson,
Ronald L. Rivest and Clifford Stein are excellent resources.

Professor Seshadhri's video lectures are a great resource in this section if
you're struggling to understand AVL trees and would appreciate a more structured
walk-through of how they work.

If you're struggling to visualise how an AVL Tree should work with smaller data
sets, try out [VisuAlgo](https://visualgo.net/en/bst). Keep in mind, this
visualisation only works with integers, not strings. This distinction is
important and will be covered in...

## Common Mistakes

- Miss-understanding string comparison
  - It should be noted that for the strings `b`, `ba` and `c`, `c > ba > b`
  - This can be confusing when debugging an AVL tree, if you have tree such that
    `"2"` is the root and `"1"` is its left child, when inserting `"10"`, it
    will become the right child of `"1"`. (And with a left-right rotation, become the new root) 
- (CRITICAL ERROR) Calculating height wrong
  - Calculating balance in an AVL tree MUST be accurate in order to know when to
    rotate properly, consider the following:
  - 0-Indexing Height: While this is convention, when 0-indexing, you may end up
    in a situation where, even though a node has children, its height is
    mistakenly calculated as 0. This is mostly an issue when attempting to store
    height instead of calculating it when needed.
- Be careful with breaks
  - Generally speaking, breaks, gotos and early returns are ill-advised because
    they make the control flow of your program confusing. It can make bugs hard
    to diagnose and introduce strange logic into your program.
  - Your code may be mostly logically correct, but a miss placed break may mess
    everything up.
    - Personally, I've had an error in my range function where I wouldn't count
      the left/right subtree of a node, if the node's value was my upper/lower
      bound, I'd just break immediately and would have a miss-count.
- Over reliance on Recursion
  - Don't get us wrong, recursion is great! But sometimes, it can lead to
    short-sighted design that doesn't take full advantage of all the tools at
    your disposal.
  - It's okay to mix iterative functions with recursive functions, or even have
    multiple recursive functions be a part of your process, you initial function
    call does not have to be recursive!
    - Private functions exists for a reason!

# Height

When balancing an AVL tree, you will need to keep track of the height of a node
to determine Balance Factor. We'll discuss why this is so important shortly. It
is convention to 0-index your heights. So, for a tree with 3 layers, (the root,
its children and grandchildren), the root would have a height of `2`.

```python
def height(n: Node) -> int:
    left_height:  int = height(n.left)  + 1 if n.left  is not None else 0
    right_height: int = height(n.right) + 1 if n.right is not None else 0

    return max(left_height, right_height)
```

# Balance Factor

For an AVL tree, calculating balance is how you determine when you need to
rotate your nodes.

```python
def balance_factor(n: Node) -> int:
    left_height:  int = n.left.height  + 1 if n.left  is not None else 0
    right_height: int = n.right.height + 1 if n.right is not None else 0

    return right_height - left_height
```

# Rotates

If you've read about rotates at all and are confused, you're not alone.
Unfortunately, the name isn't a great descriptor of what is actually happening,
so this section will make use of some visual aids. Hopefully you'll come out of
this short section with some more understanding.

<!-- markdownlint-disable MD013 MD033 -->
<div style="text-align: center;">
    <img src="./assets/AVL_Tree_Example.gif" alt="AVL Tree Rotation GIF" style="max-width: 75%; height: auto;"/>
  <figcaption>Source: <a href="https://commons.wikimedia.org/wiki/File:AVL_Tree_Example.gif" target="_blank">Bruno Schalch</a></figcaption>
</div>
<!-- markdownlint-enable MD013 MD033 -->

There are 4 possible cases of rotation. Left-Left, Left-Right, Right-Left and
Right-Right. Only Right-Right and Left-Left involve 1 rotation operation. Once
again, [VisuAlgo](https://visualgo.net/en/bst) is an invaluable resource for
trying to figure out how these rotations work. Below is a video with a good
visual guide for understanding how AVL rotations work. If you have time, you
should watch the whole video, but the clip linked should be enough. I like to
think of it as your elbow represents the new parent node, and your fist
represents the node being rotated. As you move your arm some kind of clockwise,
you are "rotating" the edge that connects them. Understanding Left-Right and
Right-Left cases of rotation are a little harder, but as long as you understand
they're simply just back-to-back rotations on adjacent nodes, it's not too bad.

<!-- markdownlint-disable MD013 MD033 -->
<a href="https://youtube.com/clip/UgkxHVgT88kgGC2U1biKuBdXNhRQKhvw8o20?si=NQrhy-xLleHJZr49" rel="noreferrer" title="Right Rotation Visual Explanation" style="text-align: center;">
    <img src="https://img.youtube.com/vi/dCF_d-zc_bQ/0.jpg" alt="Right Rotation Visual Explanation">
</a>
<!-- markdownlint-enable MD013 MD033 -->

# Useful Techniques

There are a couple of functions and techniques that can be leveraged to make
your implementation cleaner and easier.

## Traversals

When working with Binary Search Trees, traversing a tree can be extremely
helpful depending on what you're trying to do. There are 4 commonly used
traversal methods which all have different use cases. Remember the difference
between _Traversing_ and _Visiting_ a node. The first three traversal methods
are recursive and will traverse in the same order, the only difference is _when_
they visit a node.

To illustrate how each traversal works, we will be referring this following
figure.

```txt
       A
      / \
     B   C
    / \
   D   E
```

For more reading on any of the following topics, check out the relevant
GeeksforGeeks articles on
[In-Order](https://www.geeksforgeeks.org/inorder-traversal-of-binary-tree/),
[Pre-Order](https://www.geeksforgeeks.org/preorder-traversal-of-binary-tree/),
[Post-Order](https://www.geeksforgeeks.org/postorder-traversal-of-binary-tree/)
and [Level-Order](https://www.geeksforgeeks.org/level-order-tree-traversal/).
Additional thanks given to
[Shantanu Tripathi](https://medium.com/analytics-vidhya/an-easy-trick-to-derive-tree-traversal-results-in-a-single-look-8506e83974e4)
for the excellent visual aids for the various traversal algorithms.

### In-Order Traversal

In-Order traversal makes use of the BST property that all BSTs are sorted
Smallest to Largest. In-Order first traverses to the left-most node in a given
tree, then visit it, and then will return to its parent node and visit it, and
then finally begin to traverse the right sub-tree. This process continues until
all nodes are visited. Use this traversal method when you want a sorted
representation of your tree. If applied to the above figure, In-Order will visit
in the following sequence: **D, B, E, A, C**

<!-- markdownlint-disable MD013 MD033 -->
<div style="text-align: center;">
    <img src="./assets/inorder-visual.gif" alt="In-Order Visual" style="max-width: 75%; height: auto;"/>
</div>
<br>
<!-- markdownlint-enable MD013 MD033 -->

```python
def inOrder(n: Node):
  if node is None:
    return

  preOrder(node.left)
  visit(node)
  preOrder(node.right)
```

### Pre-Order Traversal

For any tree, Pre-Order traversal will visit the root, then its left, then right
subtrees. Like in all other traversal methods, Pre-Order is applied recursively
to its subtrees. Pre-Order is best used for producing deep copies and
tree-serialization. For the above figure, Pre-Order would visit in: **A, B, D,
E, C** order.

<!-- markdownlint-disable MD013 MD033 -->
<div style="text-align: center;">
    <img src="./assets/preorder-visual.gif" alt="Pre-Order Visual" style="max-width: 75%; height: auto;"/>
</div>
<br>
<!-- markdownlint-enable MD013 MD033 -->

```python
def preOrder(n: Node):
  if node is None:
    return

  visit(node)
  preOrder(node.left)
  preOrder(node.right)
```

### Post-Order Traversal

Post-Order traversal visits from the bottom up. It first traverses to the roots
of a tree, and will then visit a node when there are no children. For the above
figure, the visiting order would be: **D, E, B, C, A**. Post-Order is best used
for deletion and cleanup, because nodes can safely be deleted in visiting order.

<!-- markdownlint-disable MD013 MD033 -->
<div style="text-align: center;">
    <img src="./assets/postorder-visual.gif" alt="Post-Order Visual" style="max-width: 75%; height: auto;"/>
</div>
<br>
<!-- markdownlint-enable MD013 MD033 -->

```python
def postOrder(n: Node):
  if node is None:
    return

  postOrder(node.left)
  postOrder(node.right)
  visit(node)
```

### Level-Order Traversal

Level-Order Traversal, better known as **_Breadth First Search_** is a traversal
method characterised by visiting based on the level of a node. It is notable for
being a non-recursive traversal method, you'll want a queue when implementing
this one. Level-Order traversal is best used when you need the shortest path to
the root from any node or need to perform operations at each level of a tree.
Because we have not yet covered BFS, we won't elaborate much on Level-Order
traversal, but it is important that you know of it and when to use it.

### Functional Programming

When implementation any of the traversal methods, from the onset it may seem
exhausting with how many times you'll have to write these functions to adapt
them to any particular use case you may have. And it is... with Object-Oriented
Design. These traversal methods are prime real-estate for **_Function
callbacks_**. If you've ever programmed in JavaScript, you're likely familiar
with them. For those of us who are lucky enough to not have been bestowed that
honor, to put it simply, callbacks are functions as arguments. Using a callback,
you can write generic traversal code, and then inject tailored code to be
executed. It should be noted that callbacks, while extremely useful, are very
dangerous. Callback Hell, Overhead, Debugging Complexity, Inversion of Control,
Asynchronous Complexity and a loss of context can make working with them risky
business.

Many Object-Oriented languages have Functional Programming libraries that let us
laymen, simpletons, plebs, peons, louts or whatever classist insult you wish to
use, harness this power. Since C++11, C++ has the
[**Functional Library**](https://en.cppreference.com/w/cpp/header/functional),
which can be imported with `#include <functional>`.

## Pruning

If your program is running too slow for your liking, there are a couple of
techniques you can employ. As this section title suggests, skipping unneeded
work is a great place to start. Take a look at the below tree. If you were
taking the range between say, 10 and 29, what would you, as a person, do to save
yourself some work? Chances are, you're gonna exclude the parts of the graph
that are obviously irrelevant.

<!-- markdownlint-disable MD013 MD033 -->
<div style="text-align: center;">
    <img src="./assets/example-bst.png" alt="AVL Tree Rotation GIF" style="max-width: 100%; height: auto;"/>
</div>
<!-- markdownlint-enable MD013 MD033 -->

A common mistake many students make is to ignore the properties of a BST. Take a
good look at this graph and consider any possible short cuts to your range
function.

## Subtree Size

If you want to cut down on operations during your range functions, you can take
advantage of the inherent properties of a BST to skip a lot of work. The big
idea here is to cache how many nodes are in a given subtree, this size should
include the root node itself. Ok, so how is this helpful? Let's say you're
taking a range between `10` and `30`, when moving from the `25` node, you come
across the node `15`. Because we know that for any given node, everything to the
left of the node is smaller, and everything to right is larger than 15, but less
than 25. So, we can safely add the size of the right subtree to our total and
move on, no additional probing required.

```cpp
void Node::updateSubtreeSize() {
 int lSubsize = (this->left)  ? this->left->subtreeSize  : 0;
 int rSubsize = (this->right) ? this->right->subtreeSize : 0;
 int nSize = lSubsize + rSubsize + 1;
 if (nSize != this->subtreeSize) {
  this->subtreeSize_ = nSize;
  if (this->parent) {
   this->parent->updateSubtreeSize();
  }
 }
}
```

So what's up with this code, isn't the repeated function call expensive? Yes,
ish. It all depends on when we update SubtreeSize. Remember, this is an O(h)
function, where h is the height of the tree from that node. Ideally we don't
need to call this function very often if we only do it when necessary. Even
then, there's a potential that when `updateSubtreeSize` gets called, it doesn't
have to cascade up because there's no actual change in subtree size. While this
does make insertion slightly slower on larger trees, it does greatly speed up
our range searches, which is ultimately what we care about, and much slower by
nature.
