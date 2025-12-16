# 07_04e: NavigatableString Objects

## Overview
This notebook demonstrates NavigatableString objects in BeautifulSoup, which represent text content within HTML tags, and how to work with and modify them.

## Key Concepts

### 1. NavigatableString Objects
- Represent text content inside tags
- **`.string`**: Access text content of a tag
- **Type**: `<class 'bs4.element.NavigableString'>`
- Can be modified or replaced

### 2. Accessing String Content
- **`tag.string`**: Gets text content of tag
- Returns NavigatableString object
- Only works if tag has single string child

### 3. Modifying Strings
- **`.replace_with('new_text')`**: Replaces string content
- Modifies the parse tree
- Original tag is updated

### 4. Iterating Over Strings
- **`.stripped_strings`**: Generator of all text strings (whitespace removed)
- **`repr(string)`**: Shows string representation with quotes
- Useful for extracting all text from document

### 5. Parent-Child Relationships
- **`.parent`**: Access parent tag
- NavigatableString objects have tag parents
- Can navigate up the parse tree

## Code Breakdown

```python
from bs4 import BeautifulSoup

# Create tag with string
soup_object = BeautifulSoup('<h1 attribute_1="Heading Level 1">Future trends for IoT in 2018</h1>', 'html.parser')
tag = soup_object.h1

# Access string
tag.string  # 'Future trends for IoT in 2018'
type(tag.string)  # <class 'bs4.element.NavigatableString'>

# Modify string
our_navigatable_string = tag.string
our_navigatable_string.replace_with('NaN')
tag.string  # Now 'NaN'

# Iterate over all strings
our_html_document = '''<html>...</html>'''
our_soup_object = BeautifulSoup(our_html_document, 'html.parser')

for string in our_soup_object.stripped_strings:
    print(repr(string))
# Prints all text content with whitespace removed

# Navigate from string to parent
first_link = our_soup_object.a
first_link.string  # Text content of link
first_link.parent  # Parent tag containing the link
```

## Important Notes
- **`.string`**: Only works if tag has single string child
- If tag has multiple children, `.string` returns None
- **`.stripped_strings`**: Removes leading/trailing whitespace
- **`.replace_with()`**: Modifies parse tree in place
- NavigatableString is not a regular Python string (but similar)

## Use Cases
- Extracting text content from HTML
- Modifying HTML content
- Text analysis
- Content extraction
- Data cleaning

## String Access Methods
- **`.string`**: Single string child
- **`.strings`**: Generator of all strings (with whitespace)
- **`.stripped_strings`**: Generator of strings (whitespace removed)
- **`.get_text()`**: All text as single string

## When `.string` Returns None
- Tag has multiple children
- Tag has no text content
- Tag contains other tags with text

## Best Practices
- Use `.stripped_strings` for extracting all text
- Use `.get_text()` for simple text extraction
- Check if `.string` is None before using
- Understand tag structure before extracting
- Use appropriate method for your needs

