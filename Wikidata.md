Wikidata is open and free knowledgebase that user can edit and view structured data. Wikidata stores structured data from projects such as Wikipedia, Wikivoyage, Wiktionary, Wikisource.

Machines can read from data Wikidata using [wikimedia API](https://www.mediawiki.org/wiki/API:Main_page).

***


There are different libraries for several programming languages. I wili use [mediawiki client library for Python](https://github.com/barrust/mediawiki) to retrieve data.
Below python script searches categories and titles for Istanbul and retrieves content of page titled Istanbul.

```python
    from mediawiki import MediaWiki

    wikipedia = MediaWiki()

    # Search pages and subcategories for given category
    cat = wikipedia.categorymembers('istanbul', results=20, subcategories=True)
    print(cat)`

    # Search pages for a given title
    res = wikipedia.search('istanbul', results=20, suggestion=False)
    print(res)

    # Get the content of a page
    content = wikipedia.page('istanbul').content
    print(content)
```
Also Wikidata provides a query service using SPARQL through their query service end point [https://query.wikidata.org/sparql](https://query.wikidata.org/sparql)