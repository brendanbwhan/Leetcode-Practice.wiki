# Leetcode Practice Questions
## Top K Frequent Elements
**My Solution**<br>

**LOs**<br>
Check if key exists in dictionary<br>
`if nums[i] in hmap:`

Update value in dictionary<br>
`hmap[nums[i]] = hmap.get(nums[i]) + 1`

Sorting dictionary by descending value<br>
`sorted_dict = dict(sorted(hmap.items(), key=lambda item: item[1], reverse=True))`

Getting k first number of key in a dictionary<br>
`freq_list = list(sorted_dict.keys())[:k]`

