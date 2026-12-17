# Python Functions, Data Structures & Loops

## Overview

This project explores core Python programming concepts through practical exercises based on business scenarios. The main objective is to develop modular, reusable solutions by breaking down problems into smaller tasks and organizing the code into functions.

The exercises focus on algorithmic thinking, data manipulation, control flow, and the development of small tools to support business processes.

## Projects

### 1. Recruitment Candidate Selection

A Python-based registration and candidate classification system for an HR department.

**Key features:**
- Collects and validates candidate information.
- Calculates weighted scores based on experience, language skills, Excel proficiency, and academic qualifications.
- Classifies candidates according to predefined criteria.
- Generates a final ranking based on priority and total score.

**Concepts applied:** Functions, input validation, conditional statements, loops, lists, dictionaries, sorting, and Pandas.

### 2. Shopping Cart Abandonment Risk Segmentation

A customer segmentation exercise designed to support marketing retargeting campaigns.

**Key features:**
- Maps customer behavioural codes to predefined risk factors and marketing recommendations.
- Applies age-based adjustment factors.
- Calculates a final abandonment risk score.
- Processes customer records and presents the results in a structured DataFrame.
- Identifies customers who should be prioritized for marketing actions.

**Concepts applied:** Dictionaries, nested data structures, functions, loops, business rules, risk scoring, and Pandas.

### 3. Patient Risk Prioritization & Insurance Customer Classification

Two exercises focused on processing records and applying rule-based classification.

**Patient prioritization:**
- Processes patient information.
- Normalizes symptom descriptions.
- Assigns risk levels based on predefined criteria.
- Calculates total risk scores and ranks patients by priority.

**Insurance classification:**
- Classifies customers using a predefined risk-level dictionary.
- Calculates estimated insurance premiums based on customer age and risk category.
- Organizes customers by fraud probability and final premium.
- Produces a summary to support manual review prioritization.

**Concepts applied:** Data cleaning, string manipulation, dictionaries, functions, calculations, sorting, and Pandas.

### 4. Secure Password Generator

A configurable password generator built with modular functions.

**Key features:**
- Generates passwords with variable lengths.
- Allows users to select uppercase letters, lowercase letters, numbers, and special characters.
- Ensures at least one character from each selected group is included.
- Randomizes the final password.

**Concepts applied:** Functions, parameter validation, Python modules, NumPy random utilities, and string manipulation.

### 5. Sports Data Processing & League Statistics

An automated data processing exercise using historical match results.

**Key features:**
- Reads match results from a text file.
- Extracts teams and goals from match records.
- Calculates goals scored and conceded, wins, draws, losses, and total points.
- Identifies the highest-scoring and most-conceded teams.
- Generates a final league table ranked by points.

**Concepts applied:** File handling, data structures, sets, dictionaries, loops, functions, data processing, and Pandas.

## Technologies & Libraries

- **Python**
- **Pandas**
- **NumPy**
- **String**
- **Jupyter Notebook**

## Skills Demonstrated

- Modular programming and function design
- Algorithmic and structured problem-solving
- Data validation and transformation
- Working with lists, dictionaries, sets, and nested data structures
- Conditional logic and iteration
- File handling and data processing
- Rule-based classification and scoring
- Data presentation using Pandas DataFrames

## Repository Structure

```text
.
├── Tasca_S7_01_Creacio_de_funcions_estructures_de_dades_i_bucles.ipynb
├── historic partits.txt
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Make sure Python and Jupyter Notebook are installed.
3. Install the required libraries:

```bash
pip install pandas numpy
```

4. Open the Jupyter Notebook.
5. Run the cells in order.

**Note:** The sports data processing exercise uses the `historic partits.txt` file. Keep this file in the same directory as the notebook to ensure the relative file path works correctly.

---

*This project is part of my ongoing development in Python and Data Analytics, focusing on building a strong foundation in programming logic, data structures, and analytical problem-solving.*
