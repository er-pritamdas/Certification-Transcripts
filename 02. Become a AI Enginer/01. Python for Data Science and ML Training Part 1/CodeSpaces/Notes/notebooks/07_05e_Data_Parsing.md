# 07_05e: Data Parsing

## Overview
This notebook demonstrates advanced HTML parsing techniques using BeautifulSoup, including fetching web content, extracting text, and using the `find_all()` method with various filtering options.

## Key Concepts

### 1. Fetching Web Content
- **`urllib.request.urlopen(url)`**: Opens URL and reads content
- **Context manager**: `with` statement ensures proper cleanup
- **`.read()`**: Reads all content as bytes
- Content is then parsed with BeautifulSoup

### 2. Extracting Text
- **`.get_text()`**: Extracts all text content from HTML
- Removes all HTML tags
- Returns plain text string
- Useful for text analysis

### 3. The `find_all()` Method
- **Most powerful method** for searching parse tree
- **`soup.find_all('tag_name')`**: Find all tags by name
- Returns list of matching tags
- Supports multiple filter types

### 4. Filtering Options

#### Name Argument
- **`find_all('li')`**: Find all `<li>` tags
- Simple tag name filtering

#### Keyword Argument
- **`find_all(id='link 7')`**: Find tags with specific attribute
- Searches by attribute value

#### String Argument
- **`find_all('ol')`**: Find tags containing specific structure
- Can combine with other filters

#### List Argument
- **`find_all(['ol', 'b'])`**: Find multiple tag types
- Returns all matching tags

#### Regular Expression
- **`find_all(re.compile('t'))`**: Find tags matching pattern
- Pattern matches tag names starting with 't'
- **`find_all(string=re.compile('data'))`**: Find strings containing 'data'

#### Boolean Value
- **`find_all(True)`**: Find all tags
- Returns every tag in document

#### String Objects (for links)
- **`find_all('a')`**: Find all anchor tags
- **`.get('href')`**: Extract href attribute
- Useful for extracting all links

## Code Breakdown

```python
from bs4 import BeautifulSoup
import urllib.request
import re

# Fetch web content
with urllib.request.urlopen('https://raw.githubusercontent.com/.../IoT-2018.html') as response:
    html = response.read()

# Parse HTML
soup = BeautifulSoup(html, 'html.parser')

# Extract all text
text_only = soup.get_text()
print(text_only)

# Find all by name
soup.find_all('li')

# Find by keyword (attribute)
soup.find_all(id='link 7')

# Find by string
soup.find_all('ol')

# Find multiple types
soup.find_all(['ol', 'b'])

# Find by regular expression (tag names)
t = re.compile('t')
for tag in soup.find_all(t):
    print(tag.name)

# Find all tags
for tag in soup.find_all(True):
    print(tag.name)

# Extract all links
for link in soup.find_all('a'):
    print(link.get('href'))

# Find strings by regex
soup.find_all(string=re.compile('data'))
```

## Important Notes
- **`find_all()`**: Returns list (empty if no matches)
- **`.get('attribute')`**: Safe way to get attribute (returns None if missing)
- **Regular expressions**: Powerful for pattern matching
- **String filtering**: Searches text content, not tag names
- **Multiple filters**: Can combine different filter types

## Use Cases
- Web scraping
- Data extraction
- Link collection
- Content analysis
- Automated data collection

## Common Patterns
```python
# Find all links
soup.find_all('a', href=True)

# Find tags with class
soup.find_all('div', class_='content')

# Find tags with multiple attributes
soup.find_all('a', {'href': re.compile('^http'), 'class': 'external'})

# Find and extract text
[tag.get_text() for tag in soup.find_all('p')]
```

## Best Practices
- Use specific filters to narrow results
- Combine filters for precise extraction
- Handle missing attributes gracefully
- Use regular expressions for pattern matching
- Test filters on sample HTML first
- Document your extraction logic

