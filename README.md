# python-assment-2
# Python Assignment 2: Data Structures & Conditional Statements

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Focus](https://img.shields.io/badge/Career%20Path-Data%20Analysis-orange)

## Overview

This repository contains my solutions for **Python Assignment 2**, completed as part of my transition into **Data Analysis**. Building strong fundamentals in Python data structures (`List`, `Dictionary`, `Set`) and conditional logic (`if`, `elif`, `else`) is essential for real-world data cleaning, aggregation, deduplication, and segmentation before moving into libraries like **Pandas** and **NumPy**.

---

## Topics Covered

### 1. Lists (Creation, Modification & Access)
* Creating integer and string lists (`age_list`, `name_list`)
* Modifying lists with `append()`, `insert()`, `remove()`, `pop()`, `extend()`, and `sort(reverse=True)`
* Computing basic summary statistics with `max()`, `min()`, and `sum()`
* Accessing elements via indexing, slicing (`[2:5]`), and reversing (`[::-1]`)

### 2. Dictionaries (Creation, Modification & Access)
* Creating `student_marks` mapping student names to scores (0–100 scale)
* Accessing values, adding a new record (`"Janani": 80`), and updating an existing score to `82`
* Inspecting records using `.keys()`, `.values()`, and `.items()`

### 3. Sets (Deduplication & Operations)
* Creating `my_set` from `['a', 'e', 'i', 'o', 'u', 'a', 'a', 'i']` and explaining automatic deduplication and unordered storage
* Explaining why `my_set[4] = 's'` raises a `TypeError` (sets do not support indexing)
* Computing **Union** (`|`) and **Intersection** (`&`) between `set1 = {1, 3, 5, 7, 9}` and `set2 = {2, 3, 5, 8, 10}`

### 4. Operators & Conditional Statements (`if`, `elif`, `else`)
* **Performance Category Program:** Prompts the user for a score from `0` to `10` (inclusive), validates the range, and assigns a category with custom feedback:
  * **Above Average:** Score `> 7`
  * **Average:** Score between `4` and `7` (inclusive)
  * **Below Average:** Score `< 4`

---

## Sample Output

```text
Enter your score (0 to 10): 7
Average: Good effort! Keep practicing, there's room for improvement.
