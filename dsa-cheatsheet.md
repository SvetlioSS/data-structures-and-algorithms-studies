# DSA & LeetCode Cheatsheet (JavaScript)

## Common JS Functions & Tricks

### Arrays
```javascript
// Creation
Array(n).fill(0)                    // [0, 0, 0, ...]
Array.from({ length: n }, (_, i) => i)  // [0, 1, 2, ...]
[...Array(n).keys()]                // [0, 1, 2, ...]

// Sorting
arr.sort((a, b) => a - b)           // ascending numbers
arr.sort((a, b) => b - a)           // descending numbers
arr.sort((a, b) => a.localeCompare(b))  // strings

// Search
arr.indexOf(val)                    // -1 if not found
arr.includes(val)                   // boolean
arr.find(x => x > 5)                // first match or undefined
arr.findIndex(x => x > 5)           // index or -1

// Transform
arr.map(x => x * 2)
arr.filter(x => x > 0)
arr.reduce((acc, x) => acc + x, 0)  // sum
arr.reduceRight((acc, x) => acc + x, 0)  // right to left

// Mutating
arr.push(val)       // add end, returns new length
arr.pop()           // remove end, returns element
arr.unshift(val)    // add start (O(n))
arr.shift()         // remove start (O(n))
arr.splice(i, 1)    // remove at index (O(n))
arr.reverse()       // in-place

// Non-mutating
arr.slice(start, end)   // shallow copy [start, end)
arr.concat(arr2)
arr.join('')            // array to string
[...arr]                // shallow copy
```

### Strings
```javascript
str.split('')               // to char array
str.split(' ')              // to words
str.charAt(i) or str[i]
str.charCodeAt(i)           // ASCII code
String.fromCharCode(65)     // 'A'
str.substring(start, end)   // [start, end)
str.slice(start, end)       // supports negative indices
str.toLowerCase() / str.toUpperCase()
str.trim()
str.repeat(n)
str.replace('a', 'b')       // first occurrence
str.replaceAll('a', 'b')    // all occurrences
str.startsWith('pre') / str.endsWith('suf')
str.padStart(5, '0')        // '00042'
```

### Math
```javascript
Math.max(...arr)            // max of array
Math.min(...arr)
Math.max(a, b, c)
Math.floor(x)               // round down
Math.ceil(x)                // round up
Math.round(x)               // nearest integer
Math.trunc(x)               // remove decimals
Math.abs(x)
Math.pow(base, exp) or base ** exp
Math.sqrt(x)
Math.log2(x)
parseInt(str, 10)           // string to int
Number(str)
x.toFixed(2)                // "3.14" (string!)
Number.MAX_SAFE_INTEGER     // 2^53 - 1
Number.MIN_SAFE_INTEGER
Infinity / -Infinity
```

### Objects & Maps
```javascript
// Object
Object.keys(obj)
Object.values(obj)
Object.entries(obj)         // [[key, val], ...]
Object.fromEntries(arr)     // reverse of entries
obj.hasOwnProperty(key)
key in obj

// Map (preserves insertion order, any key type)
const map = new Map()
map.set(key, val)
map.get(key)                // undefined if missing
map.has(key)
map.delete(key)
map.size
map.clear()
for (const [k, v] of map) {}

// Set
const set = new Set(arr)    // dedupe array
set.add(val)
set.has(val)
set.delete(val)
set.size
[...set]                    // back to array
```

### Bitwise Operations
```javascript
n & 1           // check if odd (1) or even (0)
n >> 1          // divide by 2 (floor)
n << 1          // multiply by 2
n & (n - 1)     // remove lowest set bit
n | (1 << i)    // set bit at position i
n & ~(1 << i)   // clear bit at position i
n ^ n           // 0 (XOR with self)
a ^ b ^ b       // a (XOR cancels out)
```

---

## Problem Patterns

### 1. Two Pointers
**Use for:** Sorted arrays, palindromes, pair sums, removing duplicates
**Complexity:** O(n) time, O(1) space

```javascript
// Opposite ends (sorted array, palindrome)
function twoSum(arr, target) {
  let left = 0, right = arr.length - 1;
  while (left < right) {
    const sum = arr[left] + arr[right];
    if (sum === target) return [left, right];
    if (sum < target) left++;
    else right--;
  }
  return [-1, -1];
}

// Same direction (fast/slow, remove duplicates)
function removeDuplicates(arr) {
  let slow = 0;
  for (let fast = 1; fast < arr.length; fast++) {
    if (arr[fast] !== arr[slow]) {
      slow++;
      arr[slow] = arr[fast];
    }
  }
  return slow + 1;
}
```

### 2. Sliding Window
**Use for:** Subarrays, substrings, max/min in window
**Complexity:** O(n) time, O(1) or O(k) space

```javascript
// Fixed size window
function maxSumWindow(arr, k) {
  let windowSum = arr.slice(0, k).reduce((a, b) => a + b, 0);
  let maxSum = windowSum;
  
  for (let i = k; i < arr.length; i++) {
    windowSum += arr[i] - arr[i - k];  // slide: add right, remove left
    maxSum = Math.max(maxSum, windowSum);
  }
  return maxSum;
}

// Variable size window (shrink when condition breaks)
function minSubarrayLen(arr, target) {
  let left = 0, sum = 0, minLen = Infinity;
  
  for (let right = 0; right < arr.length; right++) {
    sum += arr[right];
    while (sum >= target) {
      minLen = Math.min(minLen, right - left + 1);
      sum -= arr[left++];
    }
  }
  return minLen === Infinity ? 0 : minLen;
}

// With frequency map (unique chars, anagrams)
function lengthOfLongestSubstring(s) {
  const seen = new Map();
  let left = 0, maxLen = 0;
  
  for (let right = 0; right < s.length; right++) {
    if (seen.has(s[right]) && seen.get(s[right]) >= left) {
      left = seen.get(s[right]) + 1;
    }
    seen.set(s[right], right);
    maxLen = Math.max(maxLen, right - left + 1);
  }
  return maxLen;
}
```

### 3. Binary Search
**Use for:** Sorted arrays, search space reduction, find boundary
**Complexity:** O(log n) time, O(1) space

```javascript
// Standard binary search
function binarySearch(arr, target) {
  let left = 0, right = arr.length - 1;
  while (left <= right) {
    const mid = Math.floor((left + right) / 2);
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) left = mid + 1;
    else right = mid - 1;
  }
  return -1;
}

// Left boundary (first occurrence / insertion point)
function leftBound(arr, target) {
  let left = 0, right = arr.length;
  while (left < right) {
    const mid = Math.floor((left + right) / 2);
    if (arr[mid] < target) left = mid + 1;
    else right = mid;
  }
  return left;
}

// Right boundary (last occurrence)
function rightBound(arr, target) {
  let left = 0, right = arr.length;
  while (left < right) {
    const mid = Math.floor((left + right) / 2);
    if (arr[mid] <= target) left = mid + 1;
    else right = mid;
  }
  return left - 1;
}

// Search on answer (find min/max that satisfies condition)
function searchOnAnswer(lo, hi, isValid) {
  while (lo < hi) {
    const mid = Math.floor((lo + hi) / 2);
    if (isValid(mid)) hi = mid;    // mid works, try smaller
    else lo = mid + 1;              // mid doesn't work, try larger
  }
  return lo;
}
```

### 4. Hash Map / Frequency Count
**Use for:** Two sum, anagrams, duplicates, counting
**Complexity:** O(n) time, O(n) space

```javascript
// Two sum (unsorted)
function twoSum(nums, target) {
  const map = new Map();
  for (let i = 0; i < nums.length; i++) {
    const complement = target - nums[i];
    if (map.has(complement)) return [map.get(complement), i];
    map.set(nums[i], i);
  }
}

// Frequency count
function topKFrequent(nums, k) {
  const freq = new Map();
  for (const n of nums) freq.set(n, (freq.get(n) || 0) + 1);
  
  return [...freq.entries()]
    .sort((a, b) => b[1] - a[1])
    .slice(0, k)
    .map(x => x[0]);
}

// Anagram check
function isAnagram(s, t) {
  if (s.length !== t.length) return false;
  const count = {};
  for (const c of s) count[c] = (count[c] || 0) + 1;
  for (const c of t) {
    if (!count[c]) return false;
    count[c]--;
  }
  return true;
}
```

### 5. Prefix Sum
**Use for:** Range sum queries, subarray sums
**Complexity:** O(n) build, O(1) query

```javascript
// Build prefix sum
const prefix = [0];
for (const num of nums) {
  prefix.push(prefix[prefix.length - 1] + num);
}
// Sum of [i, j] = prefix[j + 1] - prefix[i]

// Subarray sum equals K
function subarraySum(nums, k) {
  const prefixCount = new Map([[0, 1]]);
  let sum = 0, count = 0;
  
  for (const num of nums) {
    sum += num;
    if (prefixCount.has(sum - k)) {
      count += prefixCount.get(sum - k);
    }
    prefixCount.set(sum, (prefixCount.get(sum) || 0) + 1);
  }
  return count;
}
```

### 6. Stack
**Use for:** Matching brackets, monotonic problems, next greater element
**Complexity:** O(n) time, O(n) space

```javascript
// Valid parentheses
function isValid(s) {
  const stack = [];
  const pairs = { ')': '(', '}': '{', ']': '[' };
  
  for (const c of s) {
    if (c in pairs) {
      if (stack.pop() !== pairs[c]) return false;
    } else {
      stack.push(c);
    }
  }
  return stack.length === 0;
}

// Monotonic stack (next greater element)
function nextGreater(nums) {
  const result = Array(nums.length).fill(-1);
  const stack = [];  // indices
  
  for (let i = 0; i < nums.length; i++) {
    while (stack.length && nums[i] > nums[stack[stack.length - 1]]) {
      result[stack.pop()] = nums[i];
    }
    stack.push(i);
  }
  return result;
}
```

---

## BFS & DFS Patterns

### Tree BFS (Level Order)
**Complexity:** O(n) time, O(w) space (w = max width)

```javascript
function levelOrder(root) {
  if (!root) return [];
  const result = [], queue = [root];
  
  while (queue.length) {
    const levelSize = queue.length;
    const level = [];
    
    for (let i = 0; i < levelSize; i++) {
      const node = queue.shift();
      level.push(node.val);
      if (node.left) queue.push(node.left);
      if (node.right) queue.push(node.right);
    }
    result.push(level);
  }
  return result;
}

// BFS with depth tracking
function minDepth(root) {
  if (!root) return 0;
  const queue = [[root, 1]];
  
  while (queue.length) {
    const [node, depth] = queue.shift();
    if (!node.left && !node.right) return depth;
    if (node.left) queue.push([node.left, depth + 1]);
    if (node.right) queue.push([node.right, depth + 1]);
  }
}
```

### Tree DFS (Recursive)
**Complexity:** O(n) time, O(h) space (h = height)

```javascript
// Preorder: root -> left -> right
function preorder(root, result = []) {
  if (!root) return result;
  result.push(root.val);
  preorder(root.left, result);
  preorder(root.right, result);
  return result;
}

// Inorder: left -> root -> right (BST gives sorted order)
function inorder(root, result = []) {
  if (!root) return result;
  inorder(root.left, result);
  result.push(root.val);
  inorder(root.right, result);
  return result;
}

// Postorder: left -> right -> root
function postorder(root, result = []) {
  if (!root) return result;
  postorder(root.left, result);
  postorder(root.right, result);
  result.push(root.val);
  return result;
}

// Max depth
function maxDepth(root) {
  if (!root) return 0;
  return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
}

// Path sum
function hasPathSum(root, target) {
  if (!root) return false;
  if (!root.left && !root.right) return root.val === target;
  return hasPathSum(root.left, target - root.val) ||
         hasPathSum(root.right, target - root.val);
}
```

### Tree DFS (Iterative with Stack)
```javascript
// Preorder iterative
function preorderIterative(root) {
  if (!root) return [];
  const result = [], stack = [root];
  
  while (stack.length) {
    const node = stack.pop();
    result.push(node.val);
    if (node.right) stack.push(node.right);  // right first
    if (node.left) stack.push(node.left);
  }
  return result;
}

// Inorder iterative
function inorderIterative(root) {
  const result = [], stack = [];
  let curr = root;
  
  while (curr || stack.length) {
    while (curr) {
      stack.push(curr);
      curr = curr.left;
    }
    curr = stack.pop();
    result.push(curr.val);
    curr = curr.right;
  }
  return result;
}
```

### Graph BFS (Shortest Path)
**Complexity:** O(V + E) time, O(V) space

```javascript
// Adjacency list BFS
function bfs(graph, start) {
  const visited = new Set([start]);
  const queue = [[start, 0]];  // [node, distance]
  
  while (queue.length) {
    const [node, dist] = queue.shift();
    
    for (const neighbor of graph[node]) {
      if (!visited.has(neighbor)) {
        visited.add(neighbor);
        queue.push([neighbor, dist + 1]);
      }
    }
  }
}

// Grid BFS (4 directions)
function shortestPath(grid) {
  const rows = grid.length, cols = grid[0].length;
  const dirs = [[0, 1], [0, -1], [1, 0], [-1, 0]];
  const queue = [[0, 0, 0]];  // [row, col, dist]
  const visited = new Set(['0,0']);
  
  while (queue.length) {
    const [r, c, dist] = queue.shift();
    if (r === rows - 1 && c === cols - 1) return dist;
    
    for (const [dr, dc] of dirs) {
      const nr = r + dr, nc = c + dc;
      const key = `${nr},${nc}`;
      
      if (nr >= 0 && nr < rows && nc >= 0 && nc < cols &&
          grid[nr][nc] === 0 && !visited.has(key)) {
        visited.add(key);
        queue.push([nr, nc, dist + 1]);
      }
    }
  }
  return -1;
}
```

### Graph DFS
**Complexity:** O(V + E) time, O(V) space

```javascript
// Connected components / flood fill
function numIslands(grid) {
  const rows = grid.length, cols = grid[0].length;
  let count = 0;
  
  function dfs(r, c) {
    if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] === '0') return;
    grid[r][c] = '0';  // mark visited
    dfs(r + 1, c); dfs(r - 1, c); dfs(r, c + 1); dfs(r, c - 1);
  }
  
  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      if (grid[r][c] === '1') {
        count++;
        dfs(r, c);
      }
    }
  }
  return count;
}

// Cycle detection (directed graph)
function hasCycle(graph, n) {
  const visited = new Set();
  const path = new Set();  // current DFS path
  
  function dfs(node) {
    if (path.has(node)) return true;   // cycle!
    if (visited.has(node)) return false;
    
    visited.add(node);
    path.add(node);
    
    for (const neighbor of (graph[node] || [])) {
      if (dfs(neighbor)) return true;
    }
    
    path.delete(node);
    return false;
  }
  
  for (let i = 0; i < n; i++) {
    if (dfs(i)) return true;
  }
  return false;
}
```

---

## Backtracking

**Use for:** Permutations, combinations, subsets, constraint satisfaction
**Complexity:** Often O(2ⁿ) or O(n!) depending on problem

### Template
```javascript
function backtrack(result, current, choices, start) {
  if (/* goal reached */) {
    result.push([...current]);  // copy!
    return;
  }
  
  for (let i = start; i < choices.length; i++) {
    if (/* invalid */) continue;      // prune
    current.push(choices[i]);          // choose
    backtrack(result, current, choices, i + 1);  // explore
    current.pop();                     // unchoose
  }
}
```

### Subsets
```javascript
function subsets(nums) {
  const result = [];
  
  function backtrack(start, current) {
    result.push([...current]);
    for (let i = start; i < nums.length; i++) {
      current.push(nums[i]);
      backtrack(i + 1, current);
      current.pop();
    }
  }
  
  backtrack(0, []);
  return result;
}

// With duplicates: sort first, skip nums[i] === nums[i-1] when i > start
```

### Permutations
```javascript
function permute(nums) {
  const result = [];
  
  function backtrack(current, used) {
    if (current.length === nums.length) {
      result.push([...current]);
      return;
    }
    
    for (let i = 0; i < nums.length; i++) {
      if (used[i]) continue;
      used[i] = true;
      current.push(nums[i]);
      backtrack(current, used);
      current.pop();
      used[i] = false;
    }
  }
  
  backtrack([], Array(nums.length).fill(false));
  return result;
}
```

### Combinations
```javascript
function combine(n, k) {
  const result = [];
  
  function backtrack(start, current) {
    if (current.length === k) {
      result.push([...current]);
      return;
    }
    
    // Prune: need k - current.length more elements
    for (let i = start; i <= n - (k - current.length) + 1; i++) {
      current.push(i);
      backtrack(i + 1, current);
      current.pop();
    }
  }
  
  backtrack(1, []);
  return result;
}

// Combination Sum (reuse elements): use backtrack(i, ...) instead of backtrack(i + 1, ...)
```

---

## Linked List Patterns

### Basic Operations
```javascript
// Node structure
class ListNode {
  constructor(val = 0, next = null) {
    this.val = val;
    this.next = next;
  }
}

// Dummy head pattern - simplifies edge cases
function operation(head) {
  const dummy = new ListNode(0, head);
  let curr = dummy;
  // ... operations
  return dummy.next;
}
```

### Reverse Linked List
```javascript
// Iterative - O(n) time, O(1) space
function reverseList(head) {
  let prev = null, curr = head;
  
  while (curr) {
    const next = curr.next;
    curr.next = prev;
    prev = curr;
    curr = next;
  }
  return prev;
}

// Recursive
function reverseListRecursive(head) {
  if (!head || !head.next) return head;
  
  const newHead = reverseListRecursive(head.next);
  head.next.next = head;
  head.next = null;
  return newHead;
}
```

### Fast & Slow Pointers
```javascript
// Find middle (slow ends at middle)
function findMiddle(head) {
  let slow = head, fast = head;
  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
  }
  return slow;  // middle (or second middle if even length)
}

// Detect cycle
function hasCycle(head) {
  let slow = head, fast = head;
  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow === fast) return true;
  }
  return false;
}

// Find cycle start (after detection, reset one pointer to head)
function detectCycle(head) {
  let slow = head, fast = head;
  
  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
    
    if (slow === fast) {
      slow = head;
      while (slow !== fast) {
        slow = slow.next;
        fast = fast.next;
      }
      return slow;  // cycle start
    }
  }
  return null;
}
```

### Common Operations
```javascript
// Merge two sorted lists
function mergeTwoLists(l1, l2) {
  const dummy = new ListNode();
  let curr = dummy;
  
  while (l1 && l2) {
    if (l1.val <= l2.val) {
      curr.next = l1;
      l1 = l1.next;
    } else {
      curr.next = l2;
      l2 = l2.next;
    }
    curr = curr.next;
  }
  curr.next = l1 || l2;
  return dummy.next;
}

// Remove Nth from end (two pointers, n gap)
function removeNthFromEnd(head, n) {
  const dummy = new ListNode(0, head);
  let fast = dummy, slow = dummy;
  
  // Move fast n+1 ahead
  for (let i = 0; i <= n; i++) fast = fast.next;
  
  // Move both until fast reaches end
  while (fast) {
    slow = slow.next;
    fast = fast.next;
  }
  
  slow.next = slow.next.next;
  return dummy.next;
}

// Check palindrome (find middle, reverse second half, compare)
function isPalindrome(head) {
  // Find middle
  let slow = head, fast = head;
  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
  }
  
  // Reverse second half
  let prev = null;
  while (slow) {
    const next = slow.next;
    slow.next = prev;
    prev = slow;
    slow = next;
  }
  
  // Compare halves
  let left = head, right = prev;
  while (right) {
    if (left.val !== right.val) return false;
    left = left.next;
    right = right.next;
  }
  return true;
}
```

---

## Dynamic Programming

### Common Patterns
```javascript
// 1D DP - Fibonacci / Climbing Stairs
function climbStairs(n) {
  let prev = 1, curr = 1;
  for (let i = 2; i <= n; i++) {
    [prev, curr] = [curr, prev + curr];
  }
  return curr;
}

// 1D DP - House Robber
function rob(nums) {
  let prev = 0, curr = 0;
  for (const num of nums) {
    [prev, curr] = [curr, Math.max(curr, prev + num)];
  }
  return curr;
}

// 2D DP - Unique Paths
function uniquePaths(m, n) {
  const dp = Array(m).fill(null).map(() => Array(n).fill(1));
  
  for (let i = 1; i < m; i++) {
    for (let j = 1; j < n; j++) {
      dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
    }
  }
  return dp[m - 1][n - 1];
}

// Longest Common Subsequence
function lcs(s1, s2) {
  const m = s1.length, n = s2.length;
  const dp = Array(m + 1).fill(null).map(() => Array(n + 1).fill(0));
  
  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (s1[i - 1] === s2[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1] + 1;
      } else {
        dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
      }
    }
  }
  return dp[m][n];
}

// 0/1 Knapsack
function knapsack(weights, values, capacity) {
  const n = weights.length;
  const dp = Array(capacity + 1).fill(0);
  
  for (let i = 0; i < n; i++) {
    for (let w = capacity; w >= weights[i]; w--) {  // reverse!
      dp[w] = Math.max(dp[w], dp[w - weights[i]] + values[i]);
    }
  }
  return dp[capacity];
}

// Coin Change (unbounded)
function coinChange(coins, amount) {
  const dp = Array(amount + 1).fill(Infinity);
  dp[0] = 0;
  
  for (let i = 1; i <= amount; i++) {
    for (const coin of coins) {
      if (coin <= i) {
        dp[i] = Math.min(dp[i], dp[i - coin] + 1);
      }
    }
  }
  return dp[amount] === Infinity ? -1 : dp[amount];
}
```

---

## Data Structures

### Heap (Min Heap Implementation)
```javascript
class MinHeap {
  constructor(compareFn = (a, b) => a - b) {
    this.heap = [];
    this.compare = compareFn;
  }
  
  push(val) {
    this.heap.push(val);
    this._bubbleUp(this.heap.length - 1);
  }
  
  pop() {
    if (!this.heap.length) return null;
    const min = this.heap[0];
    const last = this.heap.pop();
    if (this.heap.length) {
      this.heap[0] = last;
      this._bubbleDown(0);
    }
    return min;
  }
  
  peek() { return this.heap[0]; }
  size() { return this.heap.length; }
  
  _bubbleUp(i) {
    while (i > 0) {
      const parent = Math.floor((i - 1) / 2);
      if (this.compare(this.heap[parent], this.heap[i]) <= 0) break;
      [this.heap[parent], this.heap[i]] = [this.heap[i], this.heap[parent]];
      i = parent;
    }
  }
  
  _bubbleDown(i) {
    const n = this.heap.length;
    while (true) {
      let smallest = i;
      const left = 2 * i + 1, right = 2 * i + 2;
      if (left < n && this.compare(this.heap[left], this.heap[smallest]) < 0) smallest = left;
      if (right < n && this.compare(this.heap[right], this.heap[smallest]) < 0) smallest = right;
      if (smallest === i) break;
      [this.heap[i], this.heap[smallest]] = [this.heap[smallest], this.heap[i]];
      i = smallest;
    }
  }
}

// Max Heap: flip comparator
const maxHeap = new MinHeap((a, b) => b - a);
// Custom: sort by property
const freqHeap = new MinHeap((a, b) => a.freq - b.freq);
```

### Key Heap Patterns
```javascript
// Kth Largest - min heap of size k, O(n log k)
function findKthLargest(nums, k) {
  const minHeap = new MinHeap();
  for (const num of nums) {
    minHeap.push(num);
    if (minHeap.size() > k) minHeap.pop();
  }
  return minHeap.peek();
}

// Median Stream - two heaps, O(log n) insert, O(1) median
class MedianFinder {
  constructor() {
    this.maxHeap = new MinHeap((a, b) => b - a);  // left half
    this.minHeap = new MinHeap();                  // right half
  }
  
  addNum(num) {
    this.maxHeap.push(num);
    this.minHeap.push(this.maxHeap.pop());
    if (this.minHeap.size() > this.maxHeap.size()) {
      this.maxHeap.push(this.minHeap.pop());
    }
  }
  
  findMedian() {
    if (this.maxHeap.size() > this.minHeap.size()) return this.maxHeap.peek();
    return (this.maxHeap.peek() + this.minHeap.peek()) / 2;
  }
}
```

| Problem | Heap Type | Why |
|---------|-----------|-----|
| Kth largest | Min heap size k | k largest remain after pops |
| Kth smallest | Max heap size k | k smallest remain |
| Merge K sorted | Min heap | Always extract minimum |
| Median stream | Both | Max for left, min for right |
```

### Trie

```javascript
class TrieNode {
  constructor() {
    this.children = {};
    this.isEnd = false;
  }
}

class Trie {
  constructor() { this.root = new TrieNode(); }
  
  insert(word) {
    let node = this.root;
    for (const c of word) {
      if (!node.children[c]) node.children[c] = new TrieNode();
      node = node.children[c];
    }
    node.isEnd = true;
  }
  
  search(word) {
    const node = this._traverse(word);
    return node !== null && node.isEnd;
  }
  
  startsWith(prefix) {
    return this._traverse(prefix) !== null;
  }
  
  _traverse(str) {
    let node = this.root;
    for (const c of str) {
      if (!node.children[c]) return null;
      node = node.children[c];
    }
    return node;
  }
}
```

### Union Find (Disjoint Set)
```javascript
class UnionFind {
  constructor(n) {
    this.parent = Array.from({ length: n }, (_, i) => i);
    this.rank = Array(n).fill(0);
  }
  
  find(x) {
    if (this.parent[x] !== x) {
      this.parent[x] = this.find(this.parent[x]);  // path compression
    }
    return this.parent[x];
  }
  
  union(x, y) {
    const px = this.find(x), py = this.find(y);
    if (px === py) return false;
    
    // union by rank
    if (this.rank[px] < this.rank[py]) this.parent[px] = py;
    else if (this.rank[px] > this.rank[py]) this.parent[py] = px;
    else { this.parent[py] = px; this.rank[px]++; }
    return true;
  }
  
  connected(x, y) {
    return this.find(x) === this.find(y);
  }
}
```

---

## Complexity Cheat Sheet

| Pattern | Time | Space |
|---------|------|-------|
| Two Pointers | O(n) | O(1) |
| Sliding Window | O(n) | O(1) or O(k) |
| Binary Search | O(log n) | O(1) |
| Hash Map lookup | O(1) avg | O(n) |
| BFS/DFS Tree | O(n) | O(h) or O(w) |
| BFS/DFS Graph | O(V + E) | O(V) |
| Sorting | O(n log n) | O(n) |
| Heap push/pop | O(log n) | O(n) |
| Heap - Kth element | O(n log k) | O(k) |
| Trie insert/search | O(L) | O(N × L) |
| Union Find | O(α(n)) ≈ O(1) | O(n) |
| DP 1D | O(n) | O(n) or O(1) |
| DP 2D | O(n × m) | O(n × m) |
| Backtrack Subsets | O(2ⁿ) | O(n) |
| Backtrack Permutations | O(n!) | O(n) |
| Linked List reverse | O(n) | O(1) |
| Linked List cycle detect | O(n) | O(1) |

### Common Time Limits
- n ≤ 10: O(n!) - permutations OK
- n ≤ 20: O(2ⁿ) - subsets OK  
- n ≤ 500: O(n³) - triple loops OK
- n ≤ 10⁴: O(n²) - double loops OK
- n ≤ 10⁶: O(n log n) - sorting OK
- n ≤ 10⁸: O(n) - linear only
- n > 10⁸: O(log n) or O(1) needed
