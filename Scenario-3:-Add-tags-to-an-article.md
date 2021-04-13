### Scenario 1: Add tags to an article

**User:** Normal User<br>

**Persona:** The user is a Doctor who is interested in covid19, she wants to tag an article about covid19 with 'COVID-19 mortality' tag.<br>

**Preconditions:**
1. User is logged in.
2. Article detail page is displayed.
3. 'COVID-19 mortality' tag is defined in the system.

**Steps:**
1. User clicks on tags field.
2. User types 'covid'.
3. COVID-19 mortality is displayed in a dropdown while user types ahead.
4. User clicks on COVID-19 mortality from dropdown.
5. User clicks on 'save tags' button.
6. Confirmation message is displayed

**Acceptance Criteria**
1. Tag field suggests tag when user types ahead. 
2. Tag is visible on tags field when the articles page is refreshed.
3. Article is in search results when COVID-19 mortality is searched by tag.
 