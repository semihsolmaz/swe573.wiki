# Design Documents

Design artifact for TagPub project is documented under this page.
***
## Use Case Diagrams

Use Case diagram displaying high level system functionalities and external actors are below. <br>
System Use cases are grouped in 3 sub systems:
###  User management
![User management Use Cases](https://github.com/semihsolmaz/swe573/blob/main/designDiagrams/usecase-Page1.png)

### Article Management
![Article management Use Cases](https://github.com/semihsolmaz/swe573/blob/main/designDiagrams/usecase-Page-2.png)

### Activity Management
![Activity management Use Cases](https://github.com/semihsolmaz/swe573/blob/main/designDiagrams/usecase-Page-3.png)

***

## Class Diagrams
Registration, User, activity and Saved Queries classes
![Class Diagram (registration-user-query-activity)](https://github.com/semihsolmaz/swe573/blob/main/designDiagrams/classDiag1.png)
<br>Article, article representation and tag classes<br>
![Class Diagram (articleRepresentation-article-query)](https://github.com/semihsolmaz/swe573/blob/main/designDiagrams/classDiag2.png)

_Article representation class represents the related article and tokenized article data is stored as tsvector data type for improved search performance_