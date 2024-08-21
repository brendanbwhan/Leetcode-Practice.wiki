# Leetcode Practice Questions
## [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/description/)
**My Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Top_k_frequent_elements.py)

**LOs**<br>
Check if key exists in dictionary<br>
`if nums[i] in hmap:`

Update value in dictionary<br>
`hmap[nums[i]] = hmap.get(nums[i]) + 1`

Sorting dictionary by descending value<br>
`sorted_dict = dict(sorted(hmap.items(), key=lambda item: item[1], reverse=True))`

Getting k first number of key in a dictionary<br>
`freq_list = list(sorted_dict.keys())[:k]`

## [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Product_of_array_except_self.py)

**LOs**<br>
Reverse traversing an array<br>
`for i in range(len(nums)-1, -1, -1):`

Creating a default array of the same length<br>
`res = [0] * len(nums)`

## [Valid Sudoku](https://leetcode.com/problems/valid-sudoku/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Valid_sudoku.py)

**LOs**
- The key to this question was to store the element's row, column, and 3x3 box info
- Then you can use that to see if there are duplicate elements

Floor division<br>
`5 // 2 # returns 2`

## [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/description/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Longest_consecutive_sequence.py)

**LOs**

## [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Valid_palindrome.py)

**LOs**<br>
Removing all non-alphanumeric characters<br>
`s = re.sub(r'[^a-zA-Z0-9]', '', s)`

## [Two Sum II](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Two_sum_II.py)

**LOs**<br>
- Carefully dissect the question to find out that the fact that the string is sorted plays a significant role.

## [3Sum](https://leetcode.com/problems/3sum/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/3Sum.py)

**LOs**<br>
- Tough question

## [Container With Most Water](https://leetcode.com/problems/container-with-most-water/description/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Container_with_most_water.py)

**LOs**<br>
- Apparently using if statements achieves a faster runtime than using min/max functions

## [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Trapping_rain_water.py)

**LOs**<br>
Declaring two variables at once<br>
`left, right = 0, len(height) - 1`

## [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Best_time_to_buy_and_sell_stock.py)

**LOs**<br>
- Key here is to understand that you cannot buy before you sell
- Therefore, you don't want to constantly update the buy price of the stock and keep that value a minimum

## [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Longest_substring_without_repeating_characters.py)

**LOs**<br>
Enumeration<br>
`for right, char in enumerate(s):`
- The right increments by one every iteration

## [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Longest-repeating-character-replacement.py)

**LOs**<br>
Dictionary default value if key doesn't exist<br>
`count[s[right]] = count.get(s[right], 0) + 1`

## [Permutation in String](https://leetcode.com/problems/permutation-in-string/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Permutation_in_string.py)

**LOs**<br>
Substrings<br>
`str[0:2] # Hello -> He`

Sorting strings<br>
`sorted(_str_)`

Character to integer expression
`ord(_character_)`

## [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Minimum-window-substring.py)

**LOs**<br>

## [Valid Parantheses](https://leetcode.com/problems/valid-parentheses/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Valid_parantheses.py)

**LOs**<br>
- Use an array with append() and pop() to create a stack

Stack peek() in python<br>
`stack[-1]`

Check if stack is empty<br>
`if not stack:`

## [Min Stack](https://leetcode.com/problems/min-stack/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Min_stack.py)

**LOs**<br>
- In a coding question like this, where you have to implement a class, always use `self.[whatever data structure]`<br>

## [Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/description/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Evaluate_reverse_polish_notation.py)

**LOs**<br>
Join() function<br>
`myTuple = ("John", "Peter", "Vicky")`<br>
`x = "#".join(myTuple) # returns John#Peter#Vicky`

## [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Daily_temperatures.py)

## [Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/description/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Search_a_2d_matrix.py)

## [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Find_minimum_in_rotated_sorted_array)

**LOs**<br>
- In a question as such, where the array is rotated, return the element on the index pointed by "left" pointer.

## [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Invert_binary_tree.py)

**LOs**<br>
- Recursively traverse down to the child nodes

Check if null Binary Tree<br>
`if not root`

## [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/submissions/1363566872/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Maximum_depth_of_binary_tree.py)

**LOs**<br>
- When recursively calling the method always include `self.[method]`

## [Diameter of a Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/)
**Solution**<br>
[Solution](https://github.com/brendanbwhan/Leetcode-Practice/blob/main/Diameter_of_a_binary_tree.py)

**LOs**<br>
