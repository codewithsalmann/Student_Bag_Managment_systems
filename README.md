# 👜 Bag Inventory Management System (Python)

## 📖 About

This project is a simple **Bag Inventory Management System** developed in Python. It demonstrates the use of Python's built-in data structures and functions to manage a bag's information, update stock, search products, and monitor inventory.

The project is designed for beginners who want to learn Python through a practical example.

---

# 📚 Concepts Used

This project uses the following Python concepts:

* Variables
* Dictionary
* Set
* Tuple
* Functions
* Parameters
* Conditional Statements (`if`, `else`)
* Loops (`for`)
* Dictionary Traversal
* Updating Dictionary Values
* Printing Output

---

# 📂 Data Structures Used

## Dictionary

The dictionary stores information about the bag.

```python
bag = {
    "id": 1,
    "name": "Leather Bag",
    "Price": 2500,
    "Stock": 10
}
```

### Stored Information

* Bag ID
* Bag Name
* Price
* Available Stock

---

## Set

A set is used to store different bag categories.

```python
set_1 = {"Leather", "Casual", "School"}
```

Example Categories:

* Leather
* Casual
* School

---

## Tuple

A tuple stores fixed values.

```python
tuple_values = (20, 25)
```

---

# ⚙ Functions Included

## 1. `add_bag()`

Adds a new bag (display purpose).

Example:

```python
add_bag("School Bag")
```

Output

```
Add bag: School Bag
```

---

## 2. `update_stock()`

Updates the available stock.

Example

```python
update_stock(15)
```

Output

```
Updated stock to 15
```

---

## 3. `total_inventory()`

Adds additional stock to the current inventory.

Example

```python
total_inventory(5)
```

Output

```
Total inventory: 20
```

---

## 4. `search_bag()`

Searches for a bag by name.

Example

```python
search_bag("Leather Bag")
```

Output

```
Found bag:
```

If the bag does not exist:

```
Bag not found
```

---

## 5. `low_stock_alert()`

Checks whether stock is below the given threshold.

Example

```python
low_stock_alert(8)
```

Output

```
Stock level OK
```

or

```
Low stock
```

---

# 🔁 Loop Used

A **for loop** is used to display all dictionary keys.

```python
for s in bag:
    print(s)
```

Output

```
id
name
Price
Stock
```

---

# 💡 Features

* Store bag information
* Update stock quantity
* Calculate total inventory
* Search a bag
* Low stock checking
* Display dictionary keys
* Beginner-friendly code
* Easy to understand
* Uses multiple Python data structures

---

# 🎯 Learning Outcomes

After completing this project, you will understand:

* How to create and use dictionaries
* How to work with sets and tuples
* How to create reusable functions
* How to pass parameters to functions
* How to update dictionary values
* How to search data
* How to use loops
* How to build a simple inventory management system

---

# ▶️ How to Run

1. Install Python 3.x.
2. Save the program as `bag_inventory.py`.
3. Open a terminal or command prompt.
4. Run the program:

```bash
python bag_inventory.py
```

---

# 📁 Project File

```
bag_inventory.py
```

---

# 👨‍💻 Author

**Muhammad Salman**

If you found this project helpful, don't forget to ⭐ **Star** this repository on GitHub.
