
## Requirements for Pubmed article tagging system
Below are the initial set of requirements, they are subject to change in later stages.

Project specific terms are link to its [research ](https://github.com/semihsolmaz/swe573/wiki/Research) pages or [glossary](https://github.com/semihsolmaz/swe573/wiki/Glossary).

|#|Requirement|
|-|-|
|1|[Admin](https://github.com/semihsolmaz/swe573/wiki/Glossary) shall deactivate a user.|
|2|Admin shall filter user list with email address, name and surname.|
|3|Admin shall view all users.|
|4|Admin should filter system [activity](https://github.com/semihsolmaz/swe573/wiki/Glossary) log by activity type, activity target (tag or user) and user.|
|5|Admin should view system activity log.|
|6|System shall fetch and save label and category data from [Wikidata](https://github.com/semihsolmaz/swe573/wiki/Wikidata) using Wikidata URL when a tag is created.|
|7|System shall log user activity in [Activity Streams 2.0](https://github.com/semihsolmaz/swe573/wiki/Activity-Streams-2.0) format.|
|8|System shall notify users for new activities using their login email addresses.|
|9|System shall use Entrez to retrieve [PubMed](https://github.com/semihsolmaz/swe573/wiki/PubMed) articles.|
|10|System shall use Entrez to search PubMed.|
|11|[Users](https://github.com/semihsolmaz/swe573/wiki/Glossary) shall access the system using a web browser.|
|12|Users shall add a description to tags.|
|13|Users shall add multiple tags to an [article](https://github.com/semihsolmaz/swe573/wiki/Glossary) at once.|
|14|Users shall add tags to articles.|
|15|Users shall change their password using their profile page.|
|16|Users shall go to article details screen using links on search results list.|
|17|Users shall have a e-mail address and password to login to system.|
|18|Users shall have a name and surname.|
|19|Users shall receive a new password to their login email, using forgot password link in login screen.|
|20|Users shall remove a tag from articles.|
|21|Users shall search articles using [multi word terms](https://github.com/semihsolmaz/swe573/wiki/Glossary), multi word terms must be distinguished from searching with multiple single word terms.|
|22|Users shall search existing tags by name, Wikidata URL, description and label.|
|23|Users shall search for PubMed articles using tags created by the system.|
|24|Users shall search PubMed using keywords.|
|25|Users shall search PubMed with citation data.|
|26|Users shall view article tags on article details screen.|
|27|Users shall view label and category information for tags.|
|28|Users shall view search results in a list format, search result lists displays title, author, year information.|
|29|Users should share an article with another user from article detail page.|
|30|Users should view activity history of articles in article details screen.|
|31|Users should view article link on article details screen.|
|32|Users should view their activity history in their profile page.|
|33|Admin shall approve a sign up request|
|34|Admin shall deactivate a user.|
|35|Provide information about search results such as most used tags in results, context information on result|
|36|System shall generate interest information for users based on their activity|
|37|System shall sort search results based on search algorithm confidence|
|38|User shall apply for a system account using their email address and a comment|
|39|Users shall report tags on a article|
|40|Users shall save a query(search)|
|41|Users shall search articles by combining keywords with and, or and not operators|
|42|Users shall search for articles using specific field information such as author, year etc. |
|43|Users shall view related articles in article detail screen|
|44|Users should be notified of activities related to their saved queries.|
|45|Users should list possibly related untagged articles for a created article (semi-auto tagging)|


Further [questions](https://github.com/semihsolmaz/swe573/wiki/Requirement-elicitation-questions) for first customer interview.