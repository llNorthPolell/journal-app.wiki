# 1. User logs in
- AuthProvider fetches and loads user info (1 read?)
- HomePage fetches and loads list of journals owned by user (n reads, where n is number of journals)


# 2. User creates journal
Assuming user logged in:
- User clicks “Create New Journal” button
- User enters input into prompt modal and clicks Save button
- HomePage component adds a new Journal document (1 write), and a document id is returned
- Update HomePage.journalList state by inserting new journal data without refreshing the page


# 3. User goes to journal dashboard
Assuming user has logged in and journals exist:
- User goes to Dashboard screen
- DashboardProvider notifies DataProvider to load dashboard data
- DataProvider fetches Journal, Journal Entries, Dashboard configurations (n+m reads, where n = number of journal entries, m = number of dashboard configs)
- DashboardProvider parses Dashboard configuration and appends payloads for widgets 
- DashboardPage creates each widget in configuration and populates with payload 


# 4. User creates new journal entry
Assuming user has logged in and user has entered dashboard screen:
- User clicks “+New Entry” button
- JournalEntry fetches and loads topic list from DataProvider (via DashboardProvider)
- JournalEntry page displays
- User fills in fields and clicks “Post”
- Front-end validation runs 
- JournalEntry component adds new Journal_Entry document (1 write)
- Journal component updates the last_updated timestamp and adds any new topics entered in this entry (1 write)
- User is redirected to the Dashboard screen and everything under use case "3. User goes to journal dashboard" is run again.


# 5. User searches for journal
Assuming user has logged in, journals exist, and user has entered dashboard screen:
- User types in keywords 
- Dashboard component fetches filtered list of journals based on keywords
- Dashboard component displays the search results

# 6. User adds dashboard widget 
Assuming user has logged in, journals exist, user has entered dashboard screen and journal entries exist:
- User clicks gear icon 
- Widget Menu modal is displayed
- User selects required widget
- Modal displays form corresponding to desired widget
- User fills in and submits form
- Form gets journal id and next open position for widget (widget to be placed last by default) from DashboardProvider
- DashboardProvider gets journal id and next open position from DataProvider cache
- DashboardProvider stores form in temporary cache
- Dashboard refreshes with new widget
- User drags and drops widget to desired position
- DashboardProvider updates position values of impacted widgets in cache
- User clicks "Save Dashboard"
- DashboardProvider passes temporary cache containing form and updated cache to DataProvider
- DataProvider to write form to database (1 write)
- DataProvider to compare each item in its cache against the updated cache from DashboardProvider and update if a difference is detected (n writes) 