# User Configuration Manager 

A simple Python project to manage user configuration settings such as **theme**, **language**, **notifications**, and more.
This project allows you to **add**, **update**, **delete**, and **view** user settings using dictionary operations.

This version is designed for easy practice in **Jupyter Notebook** and fully matches common lab test requirements.

---

## 📌 Table of Contents
- <a href="#features">Features</a>
- <a href="#functions-included">Functions Included</a>
- <a href="#project_files">Project Files</a>
- <a href="#learning_outcomes">Learning Outcomes</a>
- <a href="#author">Author</a>

---

## 📌 Features

* Add new user settings
* Update existing settings
* Delete settings
* View all current settings in a formatted way
* Automatically converts keys and values to lowercase
* Displays clean, user‑friendly messages

---

## 🛠️ Functions Included

### 1. `add_setting(settings, setting)`

Adds a new setting to the dictionary.

* Converts key and value to lowercase
* Prevents duplicate keys

### 2. `update_setting(settings, setting)`

Updates the value of an existing setting.

* Returns an error if the setting does not exist

### 3. `delete_setting(settings, key)`

Deletes a setting from the dictionary.

* Returns an error if the key is not found

### 4. `view_settings(settings)`

Displays all current settings.

* Shows `No settings available.` if the dictionary is empty
* Capitalizes the first letter of each setting name
* Formats output line by line

---

## 📂 Project Files

This project contains only one main Python script (or notebook cell) with the following functions:

* `add_setting`
* `update_setting`
* `delete_setting`
* `view_settings`

---

## ▶️ How to Run (Jupyter Notebook Practice)

### Step 1 – Define the Functions

Paste the following code into a Jupyter cell and run it:

```python
def add_setting(settings, setting):
    key, value = setting
    key = key.lower()
    value = value.lower()

    if key in settings:
        return f"Setting '{key}' already exists! Cannot add a new setting with this name."

    settings[key] = value
    return f"Setting '{key}' added with value '{value}' successfully!"


def update_setting(settings, setting):
    key, value = setting
    key = key.lower()
    value = value.lower()

    if key in settings:
        settings[key] = value
        return f"Setting '{key}' updated to '{value}' successfully!"
    else:
        return f"Setting '{key}' does not exist! Cannot update a non-existing setting."


def delete_setting(settings, key):
    key = key.lower()

    if key in settings:
        del settings[key]
        return f"Setting '{key}' deleted successfully!"
    else:
        return "Setting not found!"


def view_settings(settings):
    if not settings:
        return "No settings available."

    result = "Current User Settings:\n"
    for key, value in settings.items():
        result += f"{key.capitalize()}: {value}\n"

    return result
```

---

### Step 2 – Create a Test Dictionary

```python
test_settings = {}
```

---

### Step 3 – Add Settings

```python
print(add_setting(test_settings, ("Theme", "Dark")))
print(add_setting(test_settings, ("Notifications", "Enabled")))
print(add_setting(test_settings, ("Volume", "High")))
```

---

### Step 4 – Update a Setting

```python
print(update_setting(test_settings, ("Theme", "Light")))
```

---

### Step 5 – Delete a Setting

```python
print(delete_setting(test_settings, "Volume"))
```

---

### Step 6 – View All Settings

```python
print(view_settings(test_settings))
```

Expected output:

```
Current User Settings:
Theme: light
Notifications: enabled
```

---

### Step 7 – Test Empty Dictionary

```python
empty_settings = {}
print(view_settings(empty_settings))
```

Output:

```
No settings available.
```

---

## ✅ Requirements

* Python 
* Jupyter Notebook (optional, for practice)

No external libraries are required.

---

## 🎯 Learning Outcomes

By completing this project, you will practice:

* Python dictionaries
* Functions with parameters and return values
* String formatting
* Conditional statements
* Clean output formatting

---

## 👨‍💻 Author

**Ranjan Singh**
📧Email: singhranjano602@gmail.com
🔗[linkedIn](https://www.linkedin.com/in/ranjan-singh-699735354/)




