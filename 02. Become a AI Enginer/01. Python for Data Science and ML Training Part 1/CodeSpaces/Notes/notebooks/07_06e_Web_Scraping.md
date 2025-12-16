# 07_06e: Web Scraping

## Overview
This notebook demonstrates a complete web scraping workflow: fetching a live webpage, parsing HTML, extracting specific content (links), and saving results to a file.

## Key Concepts

### 1. Fetching Live Web Pages
- **`urllib.request.urlopen(url)`**: Opens and reads live webpage
- Fetches real-time content from internet
- Returns HTML content as bytes

### 2. Parsing Web Content
- **`BeautifulSoup(r, 'html.parser')`**: Parses fetched HTML
- Creates navigable parse tree
- Enables content extraction

### 3. Extracting Links
- **`soup.find_all('a')`**: Finds all anchor tags
- **`.get('href')`**: Extracts href attribute (URL)
- **Filtering**: `find_all('a', attrs={'href': re.compile('^http')})`
  - Only links starting with 'http'
  - Uses regular expression pattern

### 4. Saving Results
- **`open('filename.txt', 'w')`**: Opens file for writing
- **`.write()`**: Writes content to file
- **`.flush()`**: Ensures data is written
- **`.close()`**: Closes file

### 5. Regular Expression Filtering
- **`re.compile('^http')`**: Pattern for URLs starting with 'http'
- **`^`**: Start of string
- Filters out relative URLs, mailto links, etc.

## Code Breakdown

```python
from bs4 import BeautifulSoup
import urllib.request
import re

# Fetch live webpage
r = urllib.request.urlopen('https://analytics.usa.gov').read()
soup = BeautifulSoup(r, 'html.parser')

# Preview HTML
print(soup.prettify()[:100])

# Extract all links
for link in soup.find_all('a'):
    print(link.get('href'))

# Extract all text
print(soup.get_text())

# Filter links (only HTTP URLs)
for link in soup.find_all('a', attrs={'href': re.compile('^http')}):
    print(link)

# Save to file
file = open('parsed_data.txt', 'w')
for link in soup.find_all('a', attrs={'href': re.compile('^http')}):
    soup_link = str(link)
    print(soup_link)
    file.write(soup_link)
file.flush()
file.close()
```

## Important Notes
- **Live scraping**: Fetches current webpage content
- **File writing**: Overwrites existing file ('w' mode)
- **Regular expressions**: Powerful for filtering
- **String conversion**: `str(link)` converts tag to string
- **File operations**: Always close files properly

## Use Cases
- Data collection from websites
- Link extraction
- Content monitoring
- Automated data gathering
- Research and analysis

## File Writing Modes
- **'w'**: Write (overwrites existing)
- **'a'**: Append (adds to existing)
- **'r'**: Read only
- **'x'**: Exclusive creation (fails if exists)

## Regular Expression Patterns
- **`^http`**: Starts with 'http'
- **`^https?`**: Starts with 'http' or 'https'
- **`\.com$`**: Ends with '.com'
- **`.*data.*`**: Contains 'data' anywhere

## Best Practices
- Respect robots.txt
- Add delays between requests
- Handle errors gracefully
- Check website terms of service
- Use appropriate user agents
- Save data incrementally
- Verify file operations

## Error Handling
```python
try:
    r = urllib.request.urlopen(url).read()
except urllib.error.URLError as e:
    print(f"Error: {e}")
```

## Legal and Ethical Considerations
- Check website terms of service
- Respect rate limits
- Don't overload servers
- Use data responsibly
- Consider API alternatives

