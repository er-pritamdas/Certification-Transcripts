# 07_02e: Python requests for Automating Data Collection

## Overview
This notebook demonstrates using the `requests` library to make HTTP requests and retrieve web content, along with the `difflib` library for comparing text differences.

## Key Concepts

### 1. Making HTTP Requests
- **`requests.get(url)`**: Sends GET request to URL
- Returns Response object containing server's response
- Most common method for fetching web content

### 2. Response Object Properties
- **`.headers`**: Dictionary of HTTP response headers
  - Contains metadata about the response
  - Includes content type, server info, etc.
- **`.headers['Content-Type']`**: Specific header value
  - Indicates format of response (HTML, JSON, etc.)
- **`.content`**: Raw bytes of response body
  - Use for binary data or when encoding is unknown

### 3. Text Comparison with difflib
- **`difflib.Differ()`**: Creates differ object for comparing sequences
- **`.compare(seq1, seq2)`**: Compares two sequences line by line
- Returns generator of comparison results
- **Markers**:
  - `-`: Only in first sequence
  - `+`: Only in second sequence
  - ` `: In both sequences

## Code Breakdown

```python
import requests
import difflib

# Make GET request
response = requests.get('https://www.python.org')
response  # Returns <Response [200]> (status code)

# Access headers
response.headers  # Dictionary of all headers
response.headers['Content-Type']  # Specific header

# Access content
response.content  # Raw bytes

# Text comparison
flines = 'Hello. How are you? I am fine.'
glines = 'How are you, Lillian? I am doing well.'

d = difflib.Differ()
diff = d.compare(flines, glines)

for line in diff:
    print(line)
# Shows character-by-character differences
```

## Important Notes
- **Status codes**: 200 = success, 404 = not found, 500 = server error
- **`.content`**: Returns bytes (use for binary)
- **`.text`**: Returns decoded string (use for text)
- **Headers**: Contain metadata about request/response
- **difflib**: Useful for comparing text, code, or data

## Use Cases
- Web scraping
- API interactions
- Data collection automation
- Text comparison
- Version control systems
- Content monitoring

## Response Object Methods
- **`.text`**: Decoded string content
- **`.content`**: Raw bytes
- **`.json()`**: Parse JSON response
- **`.status_code`**: HTTP status code
- **`.headers`**: Response headers
- **`.url`**: Final URL (after redirects)

## HTTP Methods
- **GET**: Retrieve data (most common for scraping)
- **POST**: Send data to server
- **PUT**: Update resource
- **DELETE**: Remove resource

## Best Practices
- Check status code before processing
- Handle exceptions (network errors, timeouts)
- Respect robots.txt and rate limits
- Use appropriate encoding
- Store responses for analysis
- Be respectful of server resources

