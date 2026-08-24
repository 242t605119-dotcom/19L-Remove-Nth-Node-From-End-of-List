# 🔗 LeetCode 19 - Remove Nth Node From End of List

## 📌 Problem

Given the head of a linked list, remove the `nth` node from the end of the list and return its head.

## 💡 Approach

Use the **Two Pointer** technique.

1. Create two pointers, `fast` and `slow`.
2. Move the `fast` pointer `n` positions ahead.
3. Move both pointers together until `fast` reaches the end.
4. The `slow` pointer will be just before the node that needs to be removed.
5. Remove that node and return the updated linked list.

## 🧪 Example

**Input:**
`head = [1,2,3,4,5]`
`n = 2`

**Output:**
`[1,2,3,5]`

### Explanation

The 2nd node from the end is `4`.

After removing `4`, the linked list becomes:

`1 → 2 → 3 → 5`

## ⏱️ Complexity

* **Time Complexity:** O(n)
* **Space Complexity:** O(1)

## 🏷️ LeetCode Details

* **Problem:** Remove Nth Node From End of List
* **Problem Number:** 19
* **Difficulty:** Medium
* **Language:** Python

## 🎯 Topics

* Linked List
* Two Pointers
* Fast and Slow Pointers

## 👩‍💻 Author

**Nandhini**
