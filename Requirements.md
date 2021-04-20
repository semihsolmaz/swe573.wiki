
## Requirements for Pubmed article tagging system
Below are the initial set of requirements, they are subject to change in later stages.

Project specific terms are link to its [research ](https://github.com/semihsolmaz/swe573/wiki/Research) pages or [glossary](https://github.com/semihsolmaz/swe573/wiki/Glossary).
### User account requirements
|#|Requirement| Related to|
|-|-|-|
|1|[Users](https://github.com/semihsolmaz/swe573/wiki/Glossary) shall have a e-mail address and password to login to system.|
|2|Users shall change their password using their profile page.|
|3|Users shall have a name and surname.|
|4|Users shall receive a new password to their login email, using forgot password link in login screen.|
|5|User shall apply for a system account using their email address and a comment|2

### Admin role requirements
|#|Requirement| Related to|
|-|-|-|
|6|[Admin](https://github.com/semihsolmaz/swe573/wiki/Glossary) shall view all users.|
|7|Admin shall filter user list with email address, name and surname.|6
|8|[Admin](https://github.com/semihsolmaz/swe573/wiki/Glossary) shall deactivate a user.|
|9|Admin shall approve a sign up request|5
|10|Admin should view system activity log.|
|11|Admin should filter system [activity](https://github.com/semihsolmaz/swe573/wiki/Glossary) log by activity type, activity target (tag or user) and user.|10

### System tasks and requirements
|#|Requirement| Related to|
|-|-|-|
|12|System shall fetch and save label and category data from [Wikidata](https://github.com/semihsolmaz/swe573/wiki/Wikidata) using Wikidata URL when a tag is created.|27
|13|System shall log user activity in [Activity Streams 2.0](https://github.com/semihsolmaz/swe573/wiki/Activity-Streams-2.0) format.|
|14|System shall notify users for new activities using their login email addresses.|13
|15|System shall use Entrez to retrieve [PubMed](https://github.com/semihsolmaz/swe573/wiki/PubMed) articles.|
|16|System shall generate interest information for users based on their activity|13

### Article Search
|#|Requirement| Related to|
|-|-|-|
|17|[Users](https://github.com/semihsolmaz/swe573/wiki/Glossary) shall search [articles](https://github.com/semihsolmaz/swe573/wiki/Glossary) using keywords.|
|18|Users shall search articles using [multi word terms](https://github.com/semihsolmaz/swe573/wiki/Glossary), multi word terms must be distinguished from searching with multiple single word terms.|17
|19|Users shall search articles by combining keywords with and, or and not operators|17
|20|Users shall search for articles using specific field information such as author, year etc. |17
|21|Users shall view search results sorted based on search algorithm confidence|23
|22|Users shall view information about search results such as most used tags in results, context information on result in search result page|23
|23|Users shall view search results in a list format, search result lists displays title, author, year information.|
|24|Users shall search for PubMed articles using tags created by the system.|
|25|Users shall search articles with citation information.|20
|26|Users shall save a query(search) in search results page| 23

### Tags
|#|Requirement| Related to|
|-|-|-|
|27|Users shall create tags related to Wikidata entries.|
|28|Users shall add a description to tags.|27
|29|Users shall view label, instance and category information for tags.| 27
|30|Users shall get suggestions from Wikidata while typing ahead a tag label in tag creation screen.|
|31|Users shall add tags to articles.|
|32|Users shall get suggestions while typing ahead a tag label in article detail screen for article tagging.|31
|33|Users shall search existing tags by name, Wikidata URL, description and label.|28, 29
|34|Users shall add multiple tags to an [article](https://github.com/semihsolmaz/swe573/wiki/Glossary) at once.|31
|35|Users shall remove a tag from articles.|31
|36|Users shall report tags on a article|
|37|Users shall follow tags to get notification for newly tagged articles|

### Article details
|#|Requirement| Related to|
|-|-|-|
|38|Users shall view article title, authors, publication name, date, abstract, references, citations information on article detail screen|15
|39|Users should view activity history of articles in article details screen.|13
|40|Users should view article link on article details screen.|
|41|Users shall view article tags on article details screen.|31
|42|Users shall view related articles in article detail screen|
|43|Users shall go to article details screen using links on search results list.|23

### Others
|#|Requirement| Related to|
|-|-|-|
|44|[Users](https://github.com/semihsolmaz/swe573/wiki/Glossary) shall access the system using a web browser.|
|45|Users should share an article with another user from article detail page.|
|46|Users should view their activity history in their profile page.|13
|47|Users should be notified of activities related to their saved queries.|26
|48|Users should list possibly related untagged articles for a created tag (semi-auto tagging)|31


Further [questions](https://github.com/semihsolmaz/swe573/wiki/Requirement-elicitation-questions) for first customer interview.