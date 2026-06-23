# 🌐 Web Scraping

## Asian Countries by Area – Wikipedia Scraper
**File:** `web_scraping.ipynb`

Scrapes the Wikipedia table listing Asian countries ranked by area using BeautifulSoup.

- **Source:** [Wikipedia – List of Asian Countries by Area](https://en.wikipedia.org/wiki/List_of_Asian_countries_by_area)
- **Libraries:** `requests`, `BeautifulSoup`, `lxml`
- **Techniques:**
  - Fetching raw HTML with `requests.get()`
  - Parsing with `BeautifulSoup` + `lxml`
  - Extracting all `<a>` tags and `href` links
  - Locating the correct `wikitable` by class
  - Iterating table rows with `find_all('tr')`
- **Skills demonstrated:** HTML parsing, table extraction, link scraping, debugging table class mismatches
