### Scenario 1: Creating a tag

**User:** Normal User<br>

**Persona:** The user is a Doctor who is interested in infectious diseases, she wants to add 'infectious disease' tag for [www.wikidata.org/wiki/Q18123741](https://www.wikidata.org/wiki/Q18123741).<br>

**Preconditions:**
1. User is logged in.
2. Tags list page is displayed.

**Steps:**
1. User clicks on 'create tag' button.
2. User enter 'www.wikidata.org/wiki/Q18123741' Wiki URL field.
3. User clicks on 'Check URL' button.
4. System checks wiki data URL and fills label and description fields.
5. User edits description field by adding following sentence 'Infectious diseases are disorders caused by organisms — such as bacteria, viruses, fungi or parasites.'
6. User clicks on 'Save' button.
7. Confirmation for tag creation is displayed.

**Acceptance Criteria**
1. Label and Descriptions fields are disabled before clicking 'Check URL' button.
2. System notifies User when they try to add an already existing URL.
3. Label and Description fields are populated automatically after clicking 'Check URL'.
4. Created tag is displayed in tags list.
5. Created tag can be added to an article.
 