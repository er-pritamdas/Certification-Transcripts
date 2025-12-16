# 07_03e: Part 1 - Objects in BeautifulSoup

## Overview
This notebook introduces BeautifulSoup, a library for parsing HTML and XML documents, focusing on understanding BeautifulSoup objects, Tag objects, and navigating parse trees.

## Key Concepts

### 1. BeautifulSoup Object
- **`BeautifulSoup(html_document, 'html.parser')`**: Parses HTML into navigable structure
- **Parser options**: 'html.parser', 'lxml', 'html5lib'
- **`.prettify()`**: Formats HTML with proper indentation
- Main object for working with parsed HTML

### 2. Tag Objects
- Represent HTML tags (e.g., `<h1>`, `<p>`, `<a>`)
- **`.name`**: Tag name (can be modified)
- **`.attrs`**: Dictionary of tag attributes
- **Access attributes**: `tag['attribute_name']`
- **Modify attributes**: `tag['new_attr'] = 'value'`
- **Delete attributes**: `del tag['attribute']`

### 3. Navigating Parse Tree
- **`.head`**: Access `<head>` tag
- **`.title`**: Access `<title>` tag
- **`.body`**: Access `<body>` tag
- **`.body.b`**: Access `<b>` tag inside `<body>`
- **`.li`**: Access first `<li>` tag
- **`.a`**: Access first `<a>` tag

## Code Breakdown

```python
from bs4 import BeautifulSoup

# Create BeautifulSoup object
our_html_document = '''<html>...</html>'''
our_soup_object = BeautifulSoup(our_html_document, 'html.parser')

# Prettify HTML
print(our_soup_object.prettify()[0:300])

# Tag objects
soup_object = BeautifulSoup('<h1 attribute_1="Heading Level 1">Future Trends for IoT in 2018</h1>', 'html.parser')
tag = soup_object.h1
type(tag)  # <class 'bs4.element.Tag'>

# Tag name
tag.name  # 'h1'
tag.name = 'heading 1'  # Can modify

# Tag attributes
tag['attribute_1']  # Access attribute
tag.attrs  # Dictionary of all attributes
tag['attribute_2'] = 'Heading Level 1*'  # Add attribute
del tag['attribute_2']  # Delete attribute

# Navigate parse tree
our_soup_object.head  # <head> tag
our_soup_object.title  # <title> tag
our_soup_object.body.b  # <b> tag in body
our_soup_object.li  # First <li> tag
our_soup_object.a  # First <a> tag
```

## Important Notes
- BeautifulSoup creates a parse tree from HTML
- Tags are accessed as attributes (e.g., `soup.title`)
- Only first matching tag is returned with direct access
- Tag names and attributes can be modified
- Parse tree navigation is intuitive but limited

## Use Cases
- Web scraping
- HTML parsing
- Data extraction
- Content analysis
- HTML manipulation

## BeautifulSoup Parsers
- **'html.parser'**: Built-in, no dependencies
- **'lxml'**: Fast, requires lxml library
- **'html5lib'**: Most lenient, slowest

## Tag Navigation Methods
- **Direct access**: `soup.tag_name` (first match only)
- **`.find()`**: Find first matching tag
- **`.find_all()`**: Find all matching tags
- **`.parent`**: Parent tag
- **`.children`**: Direct children
- **`.descendants`**: All descendants

## Best Practices
- Use appropriate parser for your needs
- Handle missing tags gracefully
- Use `.find()` or `.find_all()` for multiple matches
- Understand HTML structure before parsing
- Test with sample HTML first

