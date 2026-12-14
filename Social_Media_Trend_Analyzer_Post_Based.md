**SOCIAL MEDIA  
TREND ANALYZER**

Post-Based Design & Implementation Specification

C++ • Data Structures & Algorithms • CSV • GitHub

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>The project in one sentence<br />
</strong>A C++ application that treats each post in a simulated
social-media dataset as a graph node and uses hand-written data
structures to find top, trending and related posts.</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

*A guide for explaining the project and a specification for writing the
code*

# 1. What we are building

A C++ console application that reads a dataset of simulated social-media
posts, stores them in data structures that we write ourselves, and
answers questions about the posts. Data Structures and Algorithms (DSA)
are the main focus.

The unit of analysis is the post. Every post is one node in a graph.
Hashtags are used only to decide which posts are connected.

## Questions the application answers

- Which posts have the highest engagement?

- Which posts are trending, meaning they have high engagement and are
  recent?

- Which posts are related to a chosen post?

## Out of scope

- Hashtag rankings and hashtag analytics.

- User rankings.

- Power BI, databases, web apps, live APIs and real-time streaming.

# 2. Rules for the person or AI writing the code

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>Read this before writing any code</strong></p>
<p>Follow this specification exactly. Keep the code simple and beginner
friendly, because the team must explain every line to the instructor. If
something here does not match the files in the repository, say so and
ask before changing the design.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

- Write the data structures manually. Do not use std::vector, list,
  stack, queue, priority_queue, map, unordered_map, set, or std::sort.

- Allowed standard headers: iostream, fstream, sstream, string, iomanip
  and ctime.

- Use only: linked list, dynamic array, stack, queue, hash map, heap,
  AVL tree, graph, BFS and merge sort.

- No advanced DSA (for example tries, union-find, Dijkstra, PageRank or
  community detection).

- No inheritance, smart pointers, lambdas, move semantics or
  multithreading. Simple class templates (template \<typename T\>) are
  fine.

- Use short functions, clear names and a brief comment above each
  function saying what it does and its time complexity.

- Release memory in destructors. For classes that own pointers, delete
  the copy constructor and copy assignment so they cannot be copied by
  accident.

# 3. Dataset

Use the existing synthetic file data/raw_data/posts.csv (10,000 posts,
500 users, 11 to 18 December 2026 UTC). There is no post text column,
and no users.csv is needed.

| **Column**              | **Meaning**                        |
|-------------------------|------------------------------------|
| id                      | Unique post ID (store as a string) |
| user                    | User who made the post             |
| time                    | Unix timestamp in seconds (UTC)    |
| hashtags                | Hashtags separated by semicolons   |
| likes, comments, shares | Non-negative whole numbers         |

## Loading rules

- Look at the real file first, and reuse the CSV reading logic already
  in src/main.cpp where possible.

- Skip the header. Skip and count rows that are malformed, have a
  negative number or repeat an earlier ID.

- Convert hashtags to lowercase and remove repeats within one post. A
  post with no hashtags is still valid.

- Compute engagement = likes + comments + shares.

- Keep posts in the order they appear in the file. A post’s position (0,
  1, 2 …) is its index, used everywhere inside the program.

# 4. How the analysis works

## A. Top posts

Rank posts by engagement. Put all posts into our max heap, then remove
the best 10 (or the number the user enters).

## B. Trending posts

A trending post is popular and also new. We divide its engagement by its
age:

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p>daysOld = (latestTime - post.time) / 86400 // whole days, integer
division</p>
<p>trendScore = engagement / (daysOld + 1.0)</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

latestTime is the newest timestamp in the dataset, not the computer’s
clock. A post with 100 engagement scores 100 if it is less than one day
old, and 25 if it is three days old. We add 1 so that we never divide by
zero.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>Limitation to state honestly</strong></p>
<p>The dataset stores one total of likes, comments and shares per post.
We cannot measure how a post’s engagement grew over time, so the trend
score is a simple estimate.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## C. Related posts: the graph

- Node: one post.

- Edge: two posts share at least one hashtag.

- Edge weight: the number of hashtags they share.

- Each post keeps edges to at most its 10 best matches: more shared
  hashtags first, then higher engagement, then smaller index.

The limit of 10 keeps the graph small and fast. Because of it the graph
is directed: A may list B while B does not list A.

Building the graph without comparing every post with every other post:

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p>1. Hash map: hashtag -&gt; linked list of indexes of posts using
it</p>
<p>2. For each post i:</p>
<p>for each hashtag of i:</p>
<p>for each post j in that hashtag's list (j != i):</p>
<p>if shared[j] == 0, remember j in a "touched" list</p>
<p>shared[j] = shared[j] + 1</p>
<p>3. Push every touched j into a max heap (shared, engagement,
index)</p>
<p>4. Pop up to 10 and add them as edges of i</p>
<p>5. Reset shared[j] to 0 for the touched posts</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

Finding related posts uses Breadth-First Search (BFS) with our queue, up
to two levels. Level 1 is the direct matches of the chosen post. Level 2
is the matches of those matches. A visited array stops any post
appearing twice. Show all of level 1, then at most 10 posts from level
2, in the order BFS finds them.

# 5. Data structures and where they are used

| **Structure**                           | **Used for**                                                            | **Main cost**                        |
|-----------------------------------------|-------------------------------------------------------------------------|--------------------------------------|
| Linked list (Node + LinkedList classes) | Hashtags of a post, hash map chains, posts per hashtag, adjacency lists | Add at end O(1), with a tail pointer |
| Dynamic array                           | Holding all posts so any index is reached directly                      | Access O(1); add O(1) on average     |
| Hash map (chaining)                     | Hashtag to list of posts                                                | Find O(1) on average                 |
| AVL tree                                | Searching a post by ID                                                  | Insert and search O(log n)           |
| Max heap (array based)                  | Top posts, trending posts, best 10 matches                              | Insert and remove O(log n)           |
| Graph (adjacency list)                  | Connections between posts                                               | Space O(V + E)                       |
| Queue (linked list)                     | BFS                                                                     | Enqueue and dequeue O(1)             |
| Stack (linked list)                     | Recently viewed posts                                                   | Push and pop O(1)                    |
| Merge sort                              | Sorting all posts by engagement for export                              | O(n log n)                           |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>Why an AVL tree and not a plain BST?</strong></p>
<p>If post IDs arrive in increasing order, a plain BST becomes one long
chain and searching takes O(n). AVL rotations keep it balanced, so
searching stays O(log n).</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

The queue and stack are built on the linked list. The heap uses an array
because it needs to jump between parent and child by index. The AVL tree
uses its own nodes with left and right pointers.

# 6. Code design

## Files

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p>include/ Post.h DataStructures.h DataLoader.h PostGraph.h
TrendAnalyzer.h</p>
<p>src/ main.cpp DataStructures.cpp DataLoader.cpp PostGraph.cpp
TrendAnalyzer.cpp</p>
<p>data/raw_data/posts.csv</p>
<p>output/ ranked_posts.csv</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

- Rename the empty HashtagGraph.h and HashtagGraph.cpp files to
  PostGraph.

- Template code (LinkedList, Stack, Queue, DynamicArray) goes fully in
  DataStructures.h. HashMap, MaxHeap and AVLTree are declared there and
  written in DataStructures.cpp.

- Move the logic out of main.cpp. Remove the hashtag analytics code.
  main.cpp only shows the menu and calls other classes.

- Leave the existing processed CSV files and the notebook as they are.

## Classes

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p>struct Post { string id, user; long long time; int likes,
comments, shares,</p>
<p>engagement; LinkedList&lt;string&gt; hashtags; };</p>
<p>struct Edge { int to; int shared; };</p>
<p>struct TagEntry { string tag; LinkedList&lt;int&gt; posts; };</p>
<p>struct HeapItem { double primary; double secondary; int index; };</p>
<p>Node&lt;T&gt;, LinkedList&lt;T&gt; pushBack, popFront, getHead,
isEmpty, size</p>
<p>Stack&lt;T&gt; push, pop, top, isEmpty</p>
<p>Queue&lt;T&gt; enqueue, dequeue, isEmpty</p>
<p>DynamicArray&lt;T&gt; add, get, size</p>
<p>HashMap getOrCreate(tag), find(tag) // 1009 buckets</p>
<p>MaxHeap push, pop, isEmpty, size</p>
<p>AVLTree insert(id, index), search(id) // returns -1 if missing</p>
<p>DataLoader load(path, DynamicArray&lt;Post*&gt;&amp;)</p>
<p>PostGraph build(posts), neighbours(i), related(i), edgeCount()</p>
<p>TrendAnalyzer topByEngagement(k), trending(k),
sortByEngagement()</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

HeapItem order: larger primary wins, then larger secondary, then smaller
index. This one rule decides every tie.

| **Heap use**   | **primary**     | **secondary** |
|----------------|-----------------|---------------|
| Top posts      | engagement      | time          |
| Trending posts | trendScore      | engagement    |
| Best matches   | shared hashtags | engagement    |

sortByEngagement uses merge sort on an array of post indexes: higher
engagement first, then smaller index.

## Start-up and menu

At start, load data/raw_data/posts.csv (run the program from the
repository root), report skipped rows, then build the AVL tree and the
graph.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p>1. Dataset summary (posts, edges, earliest and latest date)</p>
<p>2. Search post by ID (show all details)</p>
<p>3. Top posts by engagement (ask how many)</p>
<p>4. Trending posts (ask how many)</p>
<p>5. Related posts (ask for a post ID)</p>
<p>6. Recently viewed posts (last 5, newest first)</p>
<p>7. Export ranked posts</p>
<p>0. Exit</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

- A post is added to the recently viewed stack when it is found through
  option 2 or 5.

- Handle a missing file, an unknown ID, a non-number menu choice and a
  count of zero or less with a clear message.

- Option 7 writes output/ranked_posts.csv with: rank, post_id, user,
  time, likes, comments, shares, engagement, trend_score.

## Build command

| g++ -std=c++17 -Wall -Iinclude src/\*.cpp -o trend |
|----------------------------------------------------|

# 7. Small test with known answers

Save these rows as data/test_posts.csv. The program should accept a file
path as an optional command-line argument so this test can be run.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p>id,user,time,hashtags,likes,comments,shares</p>
<p>P1,ali,1796947200,python;ai,20,4,2</p>
<p>P2,sara,1796947200,ai;robotics,30,5,3</p>
<p>P3,zain,1797033600,python;ai,40,8,5</p>
<p>P4,sara,1797120000,sports,100,10,10</p>
<p>P5,ali,1797120000,python,15,3,1</p>
<p>P6,hina,1797120000,robotics;ai,10,2,1</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

| **Check**               | **Expected result**                              |
|-------------------------|--------------------------------------------------|
| Engagement order        | P4 120, P3 53, P2 38, P1 26, P5 19, P6 13        |
| Trending order          | P4 120, P3 26.5, P5 19, P6 13, P2 12.67, P1 8.67 |
| Matches of P1, in order | P3, P2, P5, P6                                   |
| Related posts of P5     | Level 1: P3, P1. Level 2: P2, P6                 |
| Related posts of P4     | None                                             |

Also test: an empty file, a malformed row, a post with no hashtags and
an ID that does not exist.

# 8. Two-day plan

| **When**           | **Work**                                         | **Done when**                                      |
|--------------------|--------------------------------------------------|----------------------------------------------------|
| Day 1, first half  | Data structures                                  | Each one passes a small test                       |
| Day 1, second half | Loading, AVL search, top and trending posts      | Test results in Section 7 match                    |
| Day 2, first half  | Graph, BFS, stack history, export, menu          | Related-post tests match and the full dataset runs |
| Day 2, second half | Testing, README, GitHub, practising explanations | Every member can explain every structure           |

# 9. Explaining it to the instructor

| **Likely question**         | **Short answer**                                                          |
|-----------------------------|---------------------------------------------------------------------------|
| Why are posts the nodes?    | Our analysis is about posts, so relationships are between posts.          |
| Why a graph?                | It stores which posts are related, and BFS explores them level by level.  |
| Why a hash map?             | It gives the posts for a hashtag quickly, so we do not compare all pairs. |
| Why a heap?                 | We only need the best few, not a full sort.                               |
| Why only 10 edges per post? | Popular hashtags would otherwise create a very large number of edges.     |
| Main limitation?            | The data is synthetic and the trend score is an estimate.                 |

# 10. Submission checklist

- All data structures are written by the team and each is used by a real
  feature.

- Section 7 results match.

- The full dataset loads and every menu option works.

- The README explains the features, how to run, the structures and their
  time complexity.

- Only synthetic data is uploaded, and every member has made genuine
  commits.
