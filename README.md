# User Filter CLI
**Interactive JSON User Database Filter by Name, Age, or Email**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![JSON](https://img.shields.io/badge/JSON-Data-yellow)](https://www.json.org/)

## 🎯 Features

| Feature | Description |
|---------|-------------|
| **Name Filter** | Case-insensitive exact match on `name` field |
| **Age Filter** | Exact integer match on `age` (error handling for invalid input) |
| **Email Filter** | Case-insensitive exact match on `email`  |
| **Interactive CLI** | Prompts: "Filter by? (name/age/email)" → Enter value → Prints matches |
| **JSON Loader** | Reads 15+ sample users from `users.json` (id, name, age, email)  |

## 🏗️ Tech Stack

**Core:** Pure Python 3 (json module only)  
**Data:** `users.json` (list of dicts: 15 sample users)   
**CLI:** Input prompts + list comprehensions for filtering 

## 🚀 Quick Start

```bash
# Clone & run (no deps!)
git clone https://github.com/seb0305/User-Filter-CLI.git
cd User-Filter-CLI

# Start interactive filter
python filter_users.py
```

## 🎮 How to Use
1. Run Script

    What would you like to filter by? (name/age/email)

2. Choose Filter

    name → "Enter a name": "Bob" → Prints matching users.

    age → "Enter an age": "30" → Matches Bob (age 30).

    email → "Enter an email": "eve@example.com" → Prints Eve.

3. View Results

    Full user dict printed (e.g., {'id': 2, 'name': 'Bob', 'age': 30, 'email': 'bob@example.com'}).

4. Invalid Input

    Non-int age → "Please enter a valid integer." | Unsupported → "Not yet supported."

## 🧠 Core Algorithm
- Loads users.json → List of dicts [file:47].

- Filter Functions: List comp filtered = [user for user in users if user['field'].lower() == value.lower()].

- CLI Loop: filter_option → Call func → Print results.

- Sample: Filter age=30 → Bob & Hank? Wait, exact match only.

## 📝 Development
```bash
# Test filters
python -c "from filter_users import filter_users_by_age; filter_users_by_age(30)"

# Add users
# Edit users.json → Rerun!

# Extend CLI
# Add "country" option
```
## 🙌 Contributing
- Fork & clone

- Add new filters (e.g., age>30).

- Expand users.json with more fields.

- Test all options → Submit PR

## 📄 License
MIT - Free for educational use!