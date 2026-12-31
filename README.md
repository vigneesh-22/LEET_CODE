<p align="center">
  <img src="./assets/algo-banner.svg" alt="LeetCode Solutions Vault — Java & C++" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Total_Solved-34-fbbf24?style=flat-square" alt="Total" />
  <img src="https://img.shields.io/badge/Easy-26-22c55e?style=flat-square" alt="Easy" />
  <img src="https://img.shields.io/badge/Medium-8-f97316?style=flat-square" alt="Medium" />
  <img src="https://img.shields.io/badge/Primary-Java_(33)-0ea5e9?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Secondary-C%2B%2B_(1)-a855f7?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
</p>

A structured archive of **34 Data Structures & Algorithms solutions** organized by difficulty under `leetcode/easy/` and `leetcode/medium/` — built for interview prep, pattern recognition, and quick complexity review.

---

## Algorithmic Pattern Map

```mermaid
mindmap
  root((LEET_CODE<br/>34 Solutions))
    Arrays &amp; Windows
      Two Sum (0001)
      Remove Duplicates (0026)
      Contains Duplicate (0217)
      Max Average Subarray I (0643)
      Find Pivot Index (0724)
      Maximum Subarray (0053)
      Transpose Matrix (0898)
      Find Missing Elements (4107)
    Binary Search
      Search Insert Position (0035)
      Binary Search (0792)
      Search in Rotated Array (0033)
    Strings &amp; Two Pointers
      Length of Last Word (0058)
      Valid Palindrome (0125)
      Reverse String / II (0344, 0541)
      First Unique Char (0387)
      Reverse Words I / III (0151, 0557)
    Bit Manipulation
      Single Number (0136)
      Number of 1 Bits (0191)
      Power of Two (0231)
    Math &amp; Game Theory
      Palindrome Number (0009)
      Reverse Integer (0007)
      Happy / Ugly Number (0202, 0263)
      Fibonacci Number (1013)
      Trailing Zeroes (0172)
      Bulb Switcher C++ (0319)
      Sum of Square Numbers (0633)
      Stone Game (0909)
```

---

## Repository Structure

```text
LEET_CODE/
└── leetcode/
    ├── easy/      # 26 Java solutions
    └── medium/    # 7 Java solutions + 1 C++ solution (0319_bulb_switcher.cpp)
```

---

## Easy Problems (`leetcode/easy/` — 26)

| # | Solution File | Topic | Lang |
| :---: | :--- | :--- | :---: |
| 0001 | [`0001_two_sum.java`](leetcode/easy/0001_two_sum.java) | Array / HashMap | Java |
| 0009 | [`0009_palindrome_number.java`](leetcode/easy/0009_palindrome_number.java) | Math | Java |
| 0026 | [`0026_remove_duplicates_from_sorted_array.java`](leetcode/easy/0026_remove_duplicates_from_sorted_array.java) | Two Pointers | Java |
| 0035 | [`0035_search_insert_position.java`](leetcode/easy/0035_search_insert_position.java) | Binary Search | Java |
| 0058 | [`0058_length_of_last_word.java`](leetcode/easy/0058_length_of_last_word.java) | String | Java |
| 0125 | [`0125_valid_palindrome.java`](leetcode/easy/0125_valid_palindrome.java) | Two Pointers / String | Java |
| 0136 | [`0136_single_number.java`](leetcode/easy/0136_single_number.java) | Bit Manipulation (XOR) | Java |
| 0191 | [`0191_number_of_1_bits.java`](leetcode/easy/0191_number_of_1_bits.java) | Bit Manipulation | Java |
| 0202 | [`0202_happy_number.java`](leetcode/easy/0202_happy_number.java) | Math / Cycle Detection | Java |
| 0217 | [`0217_contains_duplicate.java`](leetcode/easy/0217_contains_duplicate.java) | Array / Hashing | Java |
| 0231 | [`0231_power_of_two.java`](leetcode/easy/0231_power_of_two.java) | Bit Manipulation | Java |
| 0263 | [`0263_ugly_number.java`](leetcode/easy/0263_ugly_number.java) | Math | Java |
| 0344 | [`0344_reverse_string.java`](leetcode/easy/0344_reverse_string.java) | Two Pointers | Java |
| 0387 | [`0387_first_unique_character_in_a_string.java`](leetcode/easy/0387_first_unique_character_in_a_string.java) | String / Frequency | Java |
| 0541 | [`0541_reverse_string_ii.java`](leetcode/easy/0541_reverse_string_ii.java) | String | Java |
| 0557 | [`0557_reverse_words_in_a_string_iii.java`](leetcode/easy/0557_reverse_words_in_a_string_iii.java) | String | Java |
| 0643 | [`0643_maximum_average_subarray_i.java`](leetcode/easy/0643_maximum_average_subarray_i.java) | Sliding Window | Java |
| 0724 | [`0724_find_pivot_index.java`](leetcode/easy/0724_find_pivot_index.java) | Prefix Sum | Java |
| 0792 | [`0792_binary_search.java`](leetcode/easy/0792_binary_search.java) | Binary Search | Java |
| 0898 | [`0898_transpose_matrix.java`](leetcode/easy/0898_transpose_matrix.java) | Matrix | Java |
| 1013 | [`1013_fibonacci_number.java`](leetcode/easy/1013_fibonacci_number.java) | Math / DP | Java |
| 1630 | [`1630_count_odd_numbers_in_an_interval_range.java`](leetcode/easy/1630_count_odd_numbers_in_an_interval_range.java) | Math | Java |
| 2491 | [`2491_smallest_even_multiple.java`](leetcode/easy/2491_smallest_even_multiple.java) | Math | Java |
| 2556 | [`2556_convert_the_temperature.java`](leetcode/easy/2556_convert_the_temperature.java) | Math | Java |
| 2575 | [`2575_minimum_cuts_to_divide_a_circle.java`](leetcode/easy/2575_minimum_cuts_to_divide_a_circle.java) | Geometry / Math | Java |
| 4107 | [`4107_find_missing_elements.java`](leetcode/easy/4107_find_missing_elements.java) | Array | Java |

---

## Medium Problems (`leetcode/medium/` — 8)

| # | Solution File | Topic | Lang |
| :---: | :--- | :--- | :---: |
| 0007 | [`0007_reverse_integer.java`](leetcode/medium/0007_reverse_integer.java) | Math / Overflow Handling | Java |
| 0033 | [`0033_search_in_rotated_sorted_array.java`](leetcode/medium/0033_search_in_rotated_sorted_array.java) | Modified Binary Search | Java |
| 0053 | [`0053_maximum_subarray.java`](leetcode/medium/0053_maximum_subarray.java) | Kadane's Algorithm | Java |
| 0151 | [`0151_reverse_words_in_a_string.java`](leetcode/medium/0151_reverse_words_in_a_string.java) | String | Java |
| 0172 | [`0172_factorial_trailing_zeroes.java`](leetcode/medium/0172_factorial_trailing_zeroes.java) | Math (Factors of 5) | Java |
| 0319 | [`0319_bulb_switcher.cpp`](leetcode/medium/0319_bulb_switcher.cpp) | Math (Perfect Squares) | C++ |
| 0633 | [`0633_sum_of_square_numbers.java`](leetcode/medium/0633_sum_of_square_numbers.java) | Two Pointers / Math | Java |
| 0909 | [`0909_stone_game.java`](leetcode/medium/0909_stone_game.java) | Game Theory | Java |

---

## Maintenance Note

- A Vim swap file (`leetcode/easy/.0058_length_of_last_word.java.swp`) is currently tracked in the repo — safe to delete and ignore via `.gitignore` (`*.swp`).
