# Build a Hash Table

A simple Python implementation of a Hash Table data structure that stores key-value pairs using a custom hashing function.  
This project supports adding, retrieving, updating, and deleting values while handling hash collisions.

## How It Works
- The hashing function converts each character in the key into its Unicode value and sums them to produce a hash.
- Each hash points to a nested dictionary allowing multiple keys with the same hash (Collision Handling)
- Keys can be added, updated, removed, and looked up efficiently

## Features
- Custom hashing function (`sum(ord(c) for c in key)`)
- Add a new key-value pair
- Update existing entries
- Delete keys
- Lookup values quickly
- Collision handling using a dictionary of dictionaries

## Example Usage
```python
from hash_table import HashTable

ht = HashTable()

# Add data
ht.add("name", "Hanna")
ht.add("age", 19)
ht.add("city", "Berlin")

# Retrieve values
print(ht.lookup("name"))  # Hanna
print(ht.lookup("age"))   # 19

# Update a value
ht.add("city", "Munich")

# Remove a value
ht.remove("age")

# Collision example
ht.add("a", "value1")
ht.add("A", "value2")

print(ht.lookup("a"))  # value1
print(ht.lookup("A"))  # value2

Project Folder
 ├─ hash_table.py   # All HashTable class logic
 └─ README.md       # Project documentation

Objectives
	•	Learn how hash tables work under the hood
	•	Practice writing hashing functions
	•	Understand collision handling
	•	Work with Python dictionaries efficiently
