# tinyurl.com/AIA-projects
---
# Algorithms in Action Projects

Here we describe possible projects for extending the [Algorithms in
Action](https://dev-aia.vercel.app/mainmenu) algorithm animation system
in semester 2, 2026,
with the clients [Lee Naish](https://lee-naish.github.io/) and Linda
Stern.  AIA was developed for the purposes of teaching computer science
algorithms.  It features textual explanations, animation and pseudocode,
run in coordinated fashion. A key feature of AIA, not found in other
algorithm animations, is that users can view an algorithm at varying
levels of detail. Starting with a high level pseudocode description
of the algorithm, with accompanying high level animation and textual
explanations, students can expand sections of the pseudocode to expose more
detail. Animation and explanations are controlled in coordinate fashion,
becoming correspondingly more detailed as the pseudocode is expanded.

The current implementation is primarily written in JavaScript, using
the popular Node.js/React framework. Most of the code been written
by students over several years and more recently Lee Naish has
done some coding also.  It is open-source with the code in a [github
repository](https://github.com/algorithms-in-action/algorithms-in-action.github.io).
The following projects aim to enhance and extend AIA. All are open-ended:
depending on progress through the semester they may be extended.  Students
participating in these projects will be contributing to a good open-source
teaching and learning tool while getting valuable software engineering
experience.  We have had excellent feedback from previous groups who have
made contributions to AIA.
As clients, we expect to have good communication with all groups.
In developing algorithm animations we don't always have a precise idea
of what will work best at the outset - it often works best for the team
to develop a prototype that we can give feedback on, before proceeding
on to further development.  There
are also some aspects we want control over, such as the details of the
pseudocode, so some changes must only be done with our explicit consent.
All the team projects will need to be merged into a single AIA version
before the end of the semester, so the way things are coordinated in
the AIA github repository throughout the semester is important.


## Project 1: Splay trees, combining insertion and search functions

Currently AIA has modules showing insertion and search using a few different tree-based data structures:
Binary Search Tree (iterative and recursive codings) and two balanced trees -- the AVL Tree (recursive coding) 
and the 2-3-4 Tree.

We would like to add a module for the Splay Tree, a self-adjusting binary search tree.  The Splay Tree
adjusts its structure at each data item access (both insert and search), using "rotation" operations. Since code for 
rotation operations has already been developed for AVL trees, and the basic structure of the Splay Tree is a
binary search tree, it is expected that 
the Splay Tree module can be built relying on and modifying existing code for Binary Search Trees and AVL trees.

One challenge in the Splay Tree animation will be visualizing how local rotations propagate to produce a
change in the overall structure of the tree. 

In developing this module, we would like the insertion and search functions to be combined so that they can
be interleaved.  Current insert/search algorithms algorithms allow multiple insertions to build the data structure
in "insert mode" followed by search operations (that don't change the data structure) in "search mode". Because
search in Splay Trees changes the data structure,interleaving multiple insert and search operations is important. Once 
the Splay Tree module has been completed with the combined insert/search, we would like modes to be 
combined in a similar way for other existing algorithm modules.

Additionally, we would like to start incorporating deletion into the tree data structures, as is currently supported
in hashing. Splay Tree and Binary Search Tree (existing module) are the highest priority as they are relatively easy to dp.


## Project 2: Radix Search: Digital Search Trees and Tries

While many searching algorithms rely on comparison of the *entire* key to be inserted or searched for with the *entire* key
of items already in the data structure, 
radix search methods examine the search keys *one small piece at a time*.  The small piece can be a single bit, or can be 
a few bits.  

Radix methods provide an easy way to handle variable-length keys, and provide reasonable worst-case performance without
the complications of balanced trees. 

This project is to build two radix searching modules into AIA: one for Digital Search Trees and one for Tries.

One challenge for both these modules is the develop a clear way of representing the bits in the keys and the bit currently under examination, and to 
visually make the link between the bits in the keys, the bit currently under examination, and the structure of the tree or trie in the animation, without crowding the screen unnecessarily.  The design can be built in conjunction with the clients, and might involve prototyping a few alternatives before deciding on the best way to accomplish this visual link.  

### Digital Search Trees

Digital search trees are similar to binary trees, but branching occurs based on the specific bits of the key (*e.g.* using the first bit at the root, the second bit at the next level, *etc.*) rather than the whole key. 

We require an AIA module for Digital Search Trees, which can be constructed largely from code already in the modules for Binary Search Tree,
Most Significant Digit Radix Sort, and Straight Radix Sort.  The visualisations in these modules are not necessarily the best, however, so
part of the brief for this team is to develop better visualisations, in consultation with the clients.  As much as possible, this team should liase with the team allocated to Project 1, to incorporate the facility they are building to combine the insert and search functions.

The structure of the Digital Search Tree depends on the order in which keys are inserted.   Therefore a drawback of Digital Search Trees is that there is no straighforward way to retrieve the items in the data structure in sorted order.  Consider, for example, successive insertion of the keys A [00001 in a 5-bit representation], S [10011], E [00101], and C [00011]. The Digital Search Tree will have the following structure:

                             A 00001
                            /       \
                          E 00101   S 10011
                          /  
                         C 00011

Note that E and S fall on either side of the root A, by virtue of their first bit being 0 and 1, respectively, even though both E and S are larger than A.  Thus a traversal will not give the keys in sorted order.  What is the structure of the tree if the keys are inserted in the order S, A, E, C?
Another drawback of Digital Search Trees is the possibility of long "stick"-like structures where keys come from a limited range, *e.g.* very small numbers, which might have several leading zeros: 00000001, 00000011, 00000010 ...  

### Radix Search Trie

The Radix Search Trie (from re*trie*val, pronounced "try") is a radix search structure that is independent of the order in which items are inserted, and therefore allows retrieval of the keys in sorted order.  The basic Radix Search trie does not  
overcome the problems of long sticks of one-way branching, but variations of the trie structure, such as the Patricia trie (*p*ractical *a*lgorithm *t*o *r*etrieve *i*nformation *c*oded *i*n *a*lphanumeric) and the multiway trie reduce the problem of one-way branching.

The keys in a trie are stored only in the leaves. The internal nodes are positioned, based on the bits that are examined, with branching occuring when one key has a 0 at the relevant bit position and the other has a 1. To search for a key, we look at the key bit by bit and traverse the trie, at each level going left where the relevant bit in the key is 0 and right when it is 1. If we get to a null leaf, the search has been unsuccessful. If we get to a non-null leaf, we do *a single comparison* of the key at the leaf with the key we are searching for, to see if the search has been successful. 

The radix search trie module will allow insertion and search in a radix search trie, where the key is examined one bit at a time.  Ideally the insertion and search functions will be combined, using the facility developed by the team working on Project 1. 

If time permits, it would be desirable to extend the binary Radix Search Trie to a multiway trie, where *R* bits are examined at a time, or to a Patricia Trie, where one-way branching is compressed, bu storing an extra variable in the node, telling which bit to look at next, *i.e.* which bits can be skipped.  


## Project 3: Linked list merge sort

Currently AIA has algorithm animations with well-developed visualisation for arrays, various
forms of trees and graphs, but the visualisation of linked lists in linked-list mergesort
is rudimentary. 

This project will develop the linked list visualisation already present in linked list mergesort,
making it more similar the array version, amongst other things. If time permits, a bottom-up version of
mergesort for lists will also be implemented (similar to the array version).

A few things are missing from the current list mergesort module or could be improved:
- Stack visualisation. This currently doesn't exist but can be based closely on the array version.
- Colour choice. For other data structures the primitives for choosing colours in the animation are done in a consistent
way that allows a global choice of the colour palette.  The same approach should be used for the linked list module and the mergesort
module that uses it. It may also be worthwhile reconsidering other aspects of the interface between these modules.
- Labeling of list cells. Currently the position of labels on list cells is rather limited and it would be good to have more flexibility
so labels and arrows (representing pointers) can be separated better. There are also other minor layout issues such exactly where the
arrows start and end.


This
project will develop the linked list visualisation already present in linked list mergesort,
with consideration of how the
code could be used or adapted to other linked list algorithms (some of
which may also be completed in this project).


### This next bit is from last year -- Lee, do you want to review and update it, based on
the work already done on the linked-list mergesort, specify what 's still to be done?

### Preferred visualisation of linked lists
### I'm not sure we need this, since there is already a visualisation.  I have left it intact
for now, so the relevant parts can be rescued  for the update.

Linked lists are best represented by either some symbol that represents
the empty list or an arrow that points to a box that is divided into
two parts (or two boxes that are joined), representing a list cell.
The first part/box will contain a list element (the head of the list)
and the second will contain the empty list symbol or an arrow pointing to
the next list cell (the tail of the list). AIA has a module that implements
graphs, including various forms of trees, and this has similar visual
elements. Extending it to support lists seems like the best solution.

### Visualisation in merge sort

Exactly how the algorithm is visualised will be determined in consultaion
with the clients, who have some ideas but these may change as prototypes
are developed.  For example, a key operation in mergesort is merging two
sorted lists **L** and **R** to form a new list **M**. The two input lists
could each be displayed horizontally, one above the other. All arrows
would point to the right. As the merge operation proceeds, the list cells
could remain in the same positions but the arrows and labels such as **L**
and **R** could change (helping illustrate that the algorithm changes pointers
but not the data in list cells). Arrows may then point right, up, down or
diagonally. At the end of the merge operation the resulting list **M**
could be re-rendered horizontally for clarity, with all arrows pointing
to the right again.

### Existing merge sort animation for lists

AIA has a prototype of merge sort for lists implemented (it doesn't
appear in the menus but can be found from the main page via the search
function). Some steps of
the execution are not animated and these need to be filled in.  However,
the main job is to change the way lists are visualised.  In the prototype,
lists are represented using two arrays: one for the data (the head of each
list) and another for the "next pointers" (the tail of each list). Thus
**head[i]** together with **tail[i]** represent the two components of a
single list cell.  Instead of a pointer to a list cell we use the index
of the arrays that represents the next list cell (so the integer **i**
represents a pointer to the list cell described above). Empty lists are
represented by "Null". The pseudocode is written so it is independent of
the way lists are represented and it should remain unchanged in this
project.  We just want the dual arrays replaced by arrows and boxes
representing pointers and list cells, respectively.

### put in some leeway for including other sorting algorithsms?

(from last year):
AIA has several sorting algorithm animations.  Some of these could be
enhanced and animations for some some simpler sorting algorithms could
be added.

Top-down merge sort is a doubly recursive algorithm and the
current animation has a very simple textual visualisation of the stack.
Both quicksort and radix exchange sort have similar recursive structure
and the AIA animations have graphical stack visualisations. Having
similar graphical visualisations for all three algorithms is desirable.

