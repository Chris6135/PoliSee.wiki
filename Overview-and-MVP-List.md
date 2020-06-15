# MVP List

PoliSee is a civic information app that allows users to look up their representatives. Users will provide their address and get a list of political figures sorted by two criteria, level of government, and the interests of the user. The user can select between local, county, state, and federal representatives, and further limit the search results by selecting key interests like education, transportation, and criminal justice. Users will be able to gather further info about each representative and save that Representative to their account. Users will then have access to a feed of news regarding their saved representatives, and be able opt into email reminders containing saved representatives contact info. 


***


actions that can only be accomplished when logged in will be marked **L**

### 1. Hosting On Heroku

### 2. Auth
  * Users can sign up, be signed in, log out, and be able to resign in with the original information.
  * The site contains a splash, login page, and sign up page. 

### 3. Representative Search
  * Uses [Google Civics API](https://developers.google.com/civic-information)
  * Users can search for representatives by their address or zip code. 
  * Users can filter the search by level of government
    * Local
    * County
    * State
    * Federal
  * User can filter the search by their interests 
    * Education
    * Criminal Justice
    * Environment 
    * Healthcare
  * Site will track how often searches with similar interests have been made in the user's local area. 
  * Shows basic info on filtered representatives  
    * Name
    * Office(political party)
    * Photo
    * Mailing Adddress
    * Email
    * Phone Number
  * Gives general information about the political history of the district. 
 
### 4 Representative Info Page 
  * Uses various APIs to gather necessary information.
  * Shows representative's voting history. 
  * shows recent news regarding the representative 
  * shows how long the Representative has served in office.
  * shows when the representative is up for re-election. 

### 5 User Edit Page
  * Available only to the current logged in user 
  * The user can edit their user information.  **L**
  * The user can edit their political interests  **L**
  * The user can view their saved representatives   **L**
    * the user can remove, or change the save state of the Representative (watched/contact)  **L**
  * The user can set up automated emails to contact them with saved representative information.   **L**
    * Automated emails will include all saved-contact representatives  **L**
    * user can create custom email lists.  **L**

### 6 User feed Page
  * Logged in users will be directed to a user-feed page instead of the splash page as root.  **L**
  * Shows news stories related to all saved representatives.   **L**
  * Filters news stories by political-interests **L**
  * shows pinned info  **L**
    * ongoing important political events **L**
    * upcoming elections.  **L**
  
### 7. Production README 
-----------------------------

### Bonus 1: Text Messages
  * site will also send text alerts along with email alerts. 

### Bonus 2: Activism
  * Location search will also show information on local activist groups who specalize in the user's political interests 

### Bonus 3: Organizations
  * integrates a special user type "Organizations" 
  * organizations can be followed by users
  * Organizations can post information that will appear on following user's feeds
  * Organizations can send emails and/or texts to following users. 

