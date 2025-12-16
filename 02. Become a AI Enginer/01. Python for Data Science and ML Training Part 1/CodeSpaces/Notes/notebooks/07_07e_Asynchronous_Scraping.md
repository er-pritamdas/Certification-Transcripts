# 07_07e: Asynchronous Scraping

## Overview
This notebook demonstrates asynchronous web scraping using `aiohttp` and `asyncio` to scrape multiple web pages concurrently, significantly improving performance compared to sequential scraping.

## Key Concepts

### 1. Asynchronous Programming
- **`async/await`**: Python's asynchronous programming syntax
- **Concurrent execution**: Multiple operations run simultaneously
- **Performance**: Much faster than sequential requests
- **`asyncio`**: Library for asynchronous I/O operations

### 2. Required Libraries
- **`aiohttp`**: Asynchronous HTTP client/server
- **`asyncio`**: Asynchronous I/O library
- **`nest_asyncio`**: Allows nested event loops (needed for Jupyter)

### 3. Async Functions
- **`async def`**: Defines asynchronous function
- **`await`**: Waits for async operation to complete
- Functions can run concurrently

### 4. Scraping Function
- **`scrap_and_save_links(text)`**: Parses HTML and saves links
- Uses BeautifulSoup to parse content
- Writes to CSV file
- **`async`**: Can run concurrently

### 5. Fetching Function
- **`fetch(session, url)`**: Fetches webpage asynchronously
- **`aiohttp.ClientSession()`**: Creates async HTTP session
- **`session.get(url)`**: Async GET request
- **`response.text()`**: Async text retrieval
- **Error handling**: Try-except for network errors

### 6. Main Scraping Function
- **`scrap(urls)`**: Orchestrates concurrent scraping
- Creates tasks for each URL
- **`asyncio.gather(*tasks)`**: Runs all tasks concurrently
- Waits for all to complete

### 7. CSV Writing
- **`csv.writer()`**: Creates CSV writer
- **`delimiter=','`**: Comma-separated values
- **`'a'` mode**: Append to file (not overwrite)
- **`writerow([link])`**: Writes single link per row

## Code Breakdown

```python
import aiohttp
import asyncio
from bs4 import BeautifulSoup
import csv
import re
import nest_asyncio
nest_asyncio.apply()  # Needed for Jupyter

# Async function to parse and save links
async def scrap_and_save_links(text):
    soup = BeautifulSoup(text, 'html.parser')
    file = open('csv_file', 'a', newline='')
    writer = csv.writer(file, delimiter=',')
    for link in soup.findAll('a', attrs={'href': re.compile('^http')}):
        link = link.get('href')
        writer.writerow([link])
    file.close()

# Async function to fetch webpage
async def fetch(session, url):
    try:
        async with session.get(url) as response:
            text = await response.text()
            task = asyncio.create_task(scrap_and_save_links(text))
            await task
    except Exception as e:
        print(str(e))

# Main function to scrape multiple URLs
async def scrap(urls):
    tasks = []
    async with aiohttp.ClientSession() as session:
        for url in urls:
            tasks.append(fetch(session, url))
        await asyncio.gather(*tasks)

# Execute scraping
urls = ['https://analytics.usa.gov/', 'https://www.python.org/', 'https://www.linkedin.com/']
asyncio.run(scrap(urls=urls))
```

## Important Notes
- **Concurrent execution**: All URLs scraped simultaneously
- **Performance**: Much faster than sequential scraping
- **Error handling**: Individual URL failures don't stop others
- **File appending**: Each URL's links appended to same file
- **Session reuse**: Single session for all requests (efficient)

## Use Cases
- Scraping multiple pages
- Large-scale data collection
- Performance-critical scraping
- API rate limit optimization
- Parallel data processing

## Asynchronous vs Synchronous
- **Synchronous**: One request at a time (slow)
- **Asynchronous**: Multiple requests concurrently (fast)
- **Speed improvement**: 3-10x faster (depending on network)

## Key Async Concepts
- **`async def`**: Async function definition
- **`await`**: Wait for async operation
- **`asyncio.create_task()`**: Create concurrent task
- **`asyncio.gather()`**: Run multiple tasks concurrently
- **`asyncio.run()`**: Execute async function

## Best Practices
- Use async for multiple requests
- Handle errors per request
- Reuse session for efficiency
- Set appropriate timeouts
- Respect rate limits
- Use connection pooling

## Performance Tips
- Batch URLs together
- Limit concurrent requests (semaphore)
- Use connection pooling
- Cache responses when possible
- Monitor resource usage

## Error Handling
```python
async def fetch(session, url):
    try:
        async with session.get(url, timeout=10) as response:
            # Process response
    except asyncio.TimeoutError:
        print(f"Timeout: {url}")
    except Exception as e:
        print(f"Error: {url} - {e}")
```

