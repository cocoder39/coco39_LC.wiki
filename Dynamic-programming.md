How to identify a DP problem:
1. optimal solution of a problem is constructed based on optimal solution of subproblems (same property as greedy)
2. subproblems overlap: subproblems used to construct one problem may also be used to construct another problem

recursion + memo: Compared with DP, recursion is sometimes straightforward. With DP, you may get opportunity to reduce memory usage
* [688. Knight Probability in Chessboard](https://github.com/cocoder39/coco39_LC/wiki/688.-Knight-Probability-in-Chessboard)
* [494. Target Sum](https://github.com/cocoder39/coco39_LC/wiki/494.-Target-Sum)
* [416. Partition Equal Subset Sum](https://github.com/cocoder39/coco39_LC/wiki/416.-Partition-Equal-Subset-Sum)
* [329. Longest Increasing Path in a Matrix](https://github.com/PuChen0211/Leetcode-Note/wiki/329.-Longest-Increasing-Path-in-a-Matrix) 
* [1866. Number of Ways to Rearrange Sticks With K Sticks Visible](https://github.com/cocoder39/coco39_LC/wiki/1866.-Number-of-Ways-to-Rearrange-Sticks-With-K-Sticks-Visible)
* [568. Maximum Vacation Days](https://github.com/cocoder39/coco39_LC/wiki/568.-Maximum-Vacation-Days)
* [1359. Count All Valid Pickup and Delivery Options](https://github.com/cocoder39/coco39_LC/wiki/1359.-Count-All-Valid-Pickup-and-Delivery-Options)

problem
* min/max value
* valid/invalid
* # valid solutions

core:
* initial state
* state transition 

* [70. Climbing Stairs](https://github.com/PuChen0211/leetcodeNote/wiki/70.-Climbing-Stairs) 
* [91. Decode Ways](https://github.com/PuChen0211/leetcodeNote/wiki/91.-Decode-Ways) 
* [338. Counting Bits](https://github.com/PuChen0211/leetcodeNote/wiki/338.-Counting-Bits) ([191. Number of 1 Bits](https://github.com/PuChen0211/leetcodeNote/wiki/191.-Number-of-1-Bits))
* [357. Count Numbers with Unique Digits](https://github.com/PuChen0211/leetcodeNote/wiki/357.-Count-Numbers-with-Unique-Digits)
* [322. Coin Change](https://github.com/PuChen0211/Leetcode-Note/wiki/322.-Coin-Change) 
* [131. Palindrome Partitioning](https://github.com/PuChen0211/leetcodeNote/wiki/131.-Palindrome-Partitioning) (backtracking)
* [279. Perfect Squares](https://github.com/PuChen0211/leetcodeNote/wiki/279.-Perfect-Squares) 
* [368. Largest Divisible Subset](https://github.com/PuChen0211/leetcodeNote/wiki/368.-Largest-Divisible-Subset)
* [204. Count Primes](https://github.com/PuChen0211/leetcodeNote/wiki/204.-Count-Primes)
* [264. Ugly Number II](https://github.com/PuChen0211/leetcodeNote/wiki/264.-Ugly-Number-II) ([263. Ugly Number](https://github.com/PuChen0211/leetcodeNote/wiki/263.-Ugly-Number)，[23. Merge k Sorted Lists](https://github.com/PuChen0211/leetcodeNote/wiki/23.-Merge-k-Sorted-Lists))
* [313. Super Ugly Number](https://github.com/PuChen0211/leetcodeNote/wiki/313.-Super-Ugly-Number) (heap sort)
* [343. Integer Break](https://github.com/PuChen0211/leetcodeNote/wiki/343.-Integer-Break)
* [413. Arithmetic Slices](https://github.com/PuChen0211/Pu211_LC/wiki/413.-Arithmetic-Slices)
* [1048. Longest String Chain](https://github.com/cocoder39/coco39_LC/wiki/1048.-Longest-String-Chain)
* [1787. Make the XOR of All Segments Equal to Zero](https://github.com/cocoder39/coco39_LC/wiki/1787.-Make-the-XOR-of-All-Segments-Equal-to-Zero)
* [1216. Valid Palindrome III](https://github.com/cocoder39/coco39_LC/wiki/1216.-Valid-Palindrome-III)

word break
* [139. Word Break](https://github.com/PuChen0211/leetcodeNote/wiki/139.-Word-Break)
* [140. Word Break II](https://github.com/PuChen0211/leetcodeNote/wiki/140.-Word-Break-II) (dfs)
* [472. Concatenated Words](https://github.com/cocoder39/coco39_LC/wiki/472.-Concatenated-Words)

enumeration  
* [198. House Robber](https://github.com/PuChen0211/leetcodeNote/wiki/198.-House-Robber)
* [213. House Robber II](https://github.com/PuChen0211/leetcodeNote/wiki/213.-House-Robber-II)
* [337. House Robber III](https://github.com/cocoder39/coco39_LC/wiki/337.-House-Robber-III)
* [376. Wiggle Subsequence](https://github.com/PuChen0211/leetcodeNote/wiki/376.-Wiggle-Subsequence) 
* [276. Paint Fence](https://github.com/PuChen0211/Leetcode-Note/wiki/276.-Paint-Fence) 
* [256. Paint House](https://github.com/PuChen0211/Leetcode-Note/wiki/256.-Paint-House) 
* [265. Paint House II](https://github.com/PuChen0211/Leetcode-Note/wiki/265.-Paint-House-II) (use input memory) 

recursion
* [96. Unique Binary Search Trees](https://github.com/PuChen0211/leetcodeNote/wiki/96.-Unique-Binary-Search-Trees) ([catalan number](https://en.wikipedia.org/wiki/Catalan_number) ([follow-ups](http://www.cppblog.com/liuhao/archive/2010/02/06/107367.aspx)))
* [95. Unique Binary Search Trees II](https://github.com/PuChen0211/leetcodeNote/wiki/95.-Unique-Binary-Search-Trees-II) 
* [241. Different Ways to Add Parentheses](https://github.com/PuChen0211/leetcodeNote/wiki/241.-Different-Ways-to-Add-Parentheses) (not DP, recursion)
* [120. Triangle](https://github.com/PuChen0211/leetcodeNote/wiki/120.-Triangle) (recursion + memo or dp)

range sum
* [303. Range Sum Query Immutable](https://github.com/PuChen0211/leetcodeNote/wiki/303.-Range-Sum-Query---Immutable) 
* [304. Range Sum Query 2D Immutable](https://github.com/PuChen0211/leetcodeNote/wiki/304.-Range-Sum-Query-2D---Immutable)
* [363. Max Sum of Rectangle No Larger Than K](https://github.com/PuChen0211/leetcodeNote/wiki/363.-Max-Sum-of-Rectangle-No-Larger-Than-K)
* [209. Minimum Size Subarray Sum](https://github.com/PuChen0211/Pu211_LC/wiki/209.-Minimum-Size-Subarray-Sum) (two pointers / binary search)

* [523. Continuous Subarray Sum](https://github.com/cocoder39/coco39_LC/wiki/523.-Continuous-Subarray-Sum) (prefix-sum + variant of 2-sum)
* [560. Subarray Sum Equals K](https://github.com/cocoder39/coco39_LC/wiki/560.-Subarray-Sum-Equals-K) (prefix-sum + variant of 2-sum)
* [1314. Matrix Block Sum](https://github.com/cocoder39/coco39_LC/wiki/1314.-Matrix-Block-Sum)

max subarray
* [53. Maximum Subarray](https://github.com/PuChen0211/leetcodeNote/wiki/53.-Maximum-Subarray) (Kadane algorithm)
* [152. Maximum Product Subarray](https://github.com/PuChen0211/leetcodeNote/wiki/152.-Maximum-Product-Subarray)
* [1352. Product of the Last K Numbers](https://github.com/cocoder39/coco39_LC/wiki/1352.-Product-of-the-Last-K-Numbers)

stock
* [121. Best Time to Buy and Sell Stock](https://github.com/PuChen0211/leetcodeNote/wiki/121.-Best-Time-to-Buy-and-Sell-Stock) ([53. Maximum Subarray](https://github.com/PuChen0211/leetcodeNote/wiki/53.-Maximum-Subarray))
* [122. Best Time to Buy and Sell Stock II](https://github.com/PuChen0211/leetcodeNote/wiki/122.-Best-Time-to-Buy-and-Sell-Stock-II) (greedy)
* [123. Best Time to Buy and Sell Stock III](https://github.com/PuChen0211/leetcodeNote/wiki/123.-Best-Time-to-Buy-and-Sell-Stock-III) ([121. Best Time to Buy and Sell Stock](https://github.com/PuChen0211/leetcodeNote/wiki/121.-Best-Time-to-Buy-and-Sell-Stock) / enumerate state)
* [188. Best Time to Buy and Sell Stock IV](https://github.com/PuChen0211/leetcodeNote/wiki/188.-Best-Time-to-Buy-and-Sell-Stock-IV) (Kadane algorithm / enumerate state)
* [309. Best Time to Buy and Sell Stock with Cooldown](https://github.com/PuChen0211/leetcodeNote/wiki/309.-Best-Time-to-Buy-and-Sell-Stock-with-Cooldown) (enumerate state with using state machine)
* [714. Best Time to Buy and Sell Stock with Transaction Fee](https://github.com/PuChen0211/Pu211_LC/wiki/714.-Best-Time-to-Buy-and-Sell-Stock-with-Transaction-Fee) (enumerate state)

longest increasing sequence
* [300. Longest Increasing Subsequence](https://github.com/PuChen0211/leetcodeNote/wiki/300.-Longest-Increasing-Subsequence) (dp / binary search)
* [334. Increasing Triplet Subsequence](https://github.com/PuChen0211/leetcodeNote/wiki/334.-Increasing-Triplet-Subsequence)
* [354. Russian Doll Envelopes](https://github.com/PuChen0211/leetcodeNote/wiki/354.-Russian-Doll-Envelopes)
* Interval Scheduling
    * [646. Maximum Length of Pair Chain](https://github.com/cocoder39/coco39_LC/wiki/646.-Maximum-Length-of-Pair-Chain)
* [1626. Best Team With No Conflicts](https://github.com/cocoder39/coco39_LC/wiki/1626.-Best-Team-With-No-Conflicts)

Misc
* [32. Longest Valid Parentheses](https://github.com/PuChen0211/leetcodeNote/wiki/32.-Longest-Valid-Parentheses) (stack invalid index / dp extends gap)
* [361. Bomb Enemy](https://github.com/PuChen0211/leetcodeNote/wiki/361.-Bomb-Enemy)
* [1931. Painting a Grid With Three Different Colors](https://github.com/cocoder39/coco39_LC/wiki/1931.-Painting-a-Grid-With-Three-Different-Colors) (bit mask + dfs + dp)

2D

string match
* [10. Regular Expression Matching](https://github.com/PuChen0211/leetcodeNote/wiki/10.-Regular-Expression-Matching)
* [44. Wildcard Matching](https://github.com/PuChen0211/leetcodeNote/wiki/44.-Wildcard-Matching) (rolling array, add two pointers later)
* [72. Edit Distance](https://github.com/PuChen0211/leetcodeNote/wiki/72.-Edit-Distance) (rolling array)
* [161. One Edit Distance](https://github.com/PuChen0211/leetcodeNote/wiki/161.-One-Edit-Distance) (two pointers)
* [115. Distinct Subsequences](https://github.com/PuChen0211/leetcodeNote/wiki/115.-Distinct-Subsequences) (rolling array)
* [97. Interleaving String](https://github.com/PuChen0211/leetcodeNote/wiki/97.-Interleaving-String) (rolling array)
* [5. Longest Palindromic Substring](https://github.com/PuChen0211/Pu211_LC/wiki/5.-Longest-Palindromic-Substring)
* [712. Minimum ASCII Delete Sum for Two Strings](https://github.com/PuChen0211/Pu211_LC/wiki/712.-Minimum-ASCII-Delete-Sum-for-Two-Strings)
* [718. Maximum Length of Repeated Subarray](https://github.com/cocoder39/coco39_LC/wiki/718.-Maximum-Length-of-Repeated-Subarray)
* [1143. Longest Common Subsequence](https://github.com/cocoder39/coco39_LC/wiki/1143.-Longest-Common-Subsequence)
* [2060. Check if an Original String Exists Given Two Encoded Strings](https://github.com/cocoder39/coco39_LC/wiki/2060.-Check-if-an-Original-String-Exists-Given-Two-Encoded-Strings)

matrix
* [62. Unique Paths](https://github.com/PuChen0211/leetcodeNote/wiki/62.-Unique-Paths) (rolling array, combination number) (path)
* [63. Unique Paths II](https://github.com/PuChen0211/leetcodeNote/wiki/63.-Unique-Paths-II) (path, rolling array)
* [64. Minimum Path Sum](https://github.com/PuChen0211/leetcodeNote/wiki/64.-Minimum-Path-Sum) (path, rolling array)
* [174. Dungeon Game](https://github.com/PuChen0211/leetcodeNote/wiki/174.-Dungeon-Game) (path, rolling array)
* [221. Maximal Square](https://github.com/PuChen0211/leetcodeNote/wiki/221.-Maximal-Square) (height)
* [84. Largest Rectangle in Histogram](https://github.com/PuChen0211/leetcodeNote/wiki/84.-Largest-Rectangle-in-Histogram) (not dp, monotonically increasing stack) 
* [85. Maximal Rectangle](https://github.com/PuChen0211/leetcodeNote/wiki/85.-Maximal-Rectangle) (height, [84. Largest Rectangle in Histogram](https://github.com/PuChen0211/leetcodeNote/wiki/84.-Largest-Rectangle-in-Histogram))
* [750. Number Of Corner Rectangles](https://github.com/PuChen0211/Pu211_LC/wiki/750.-Number-Of-Corner-Rectangles)

1d to 2d
* [132. Palindrome Partitioning II](https://github.com/PuChen0211/leetcodeNote/wiki/132.-Palindrome-Partitioning-II) 
* [312. Burst Balloons](https://github.com/PuChen0211/leetcodeNote/wiki/312.-Burst-Balloons)
* [375. Guess Number Higher or Lower II](https://github.com/PuChen0211/leetcodeNote/wiki/375.-Guess-Number-Higher-or-Lower-II) (minmax)


3D

string 
* [87. Scramble String](https://github.com/PuChen0211/leetcodeNote/wiki/87.-Scramble-String) (recursion)

Minimax
* [877. Stone Game](https://github.com/cocoder39/coco39_LC/wiki/877.-Stone-Game)
* [1140. Stone Game II](https://github.com/cocoder39/coco39_LC/wiki/1140.-Stone-Game-II)
* [1686. Stone Game VI](https://github.com/cocoder39/coco39_LC/wiki/1686.-Stone-Game-VI) (greedy)
* [1690. Stone Game VII](https://github.com/cocoder39/coco39_LC/wiki/1690.-Stone-Game-VII)

Knapsack Problem
* 0-1 Knapsack Problem
    * [1235. Maximum Profit in Job Scheduling](https://github.com/cocoder39/coco39_LC/wiki/1235.-Maximum-Profit-in-Job-Scheduling)
* Bounded Knapsack Problem
* Unbounded Knapsack problem
    * [518. Coin Change 2](https://github.com/cocoder39/coco39_LC/wiki/518.-Coin-Change-2)
    * [377. Combination Sum IV](https://github.com/PuChen0211/leetcodeNote/wiki/377.-Combination-Sum-IV) 

Jump Game (dp or greedy kinda of like BFS)
* [45. Jump Game II](https://github.com/cocoder39/coco39_LC/wiki/45.-Jump-Game-II)
* [1326. Minimum Number of Taps to Open to Water a Garden](https://github.com/cocoder39/coco39_LC/wiki/1326.-Minimum-Number-of-Taps-to-Open-to-Water-a-Garden)
* [1024. Video Stitching](https://github.com/cocoder39/coco39_LC/wiki/1024.-Video-Stitching)
* [1871. Jump Game VII](https://github.com/cocoder39/coco39_LC/wiki/1871.-Jump-Game-VII)

左右双向dp
* [1937. Maximum Number of Points with Cost](https://github.com/cocoder39/coco39_LC/wiki/1937.-Maximum-Number-of-Points-with-Cost)
* [42. Trapping Rain Water](https://github.com/cocoder39/coco39_LC/wiki/42.-Trapping-Rain-Water)
