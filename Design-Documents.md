Design documents including diagrams and other documentation for TagPub project can be accessed via this page.
* [Use case diagrams](https://github.com/semihsolmaz/swe573/wiki/Use-Case-Diagrams)
* [Class diagrams](https://github.com/semihsolmaz/swe573/wiki/Class-diagrams)
* [Sequence Diagrams](https://github.com/semihsolmaz/swe573/wiki/Sequence-Diagrams)
* [Activity Diagrams](https://github.com/semihsolmaz/swe573/wiki/Activity-Diagrams)
***

### High level system overview:
![system context diagram](https://github.com/semihsolmaz/swe573/blob/main/designDiagrams/tagpub-context.png)
* Tagpub is a web application, it requires a browser for it UI.
* Article data is fetched using Entrez in XML format.
* Tag data is fetched from Wikidata API in JSON format.
* PostgreSQL is chosen for its native text search capabilities.


