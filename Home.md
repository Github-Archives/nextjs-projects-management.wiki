## Welcome to the nextjs-projects-management wiki!
#### General Development Roadmap
- **Extract all form stuff to new component**
- **By doing that we will now be prop drilling. So setup global state management**
- **On a new branch: Setup `<TaskCard>/<DialogModal>` to write 'textContent' to database**

1. TaskCard Title is fixed when created, immutable!... When you click the big Blue "Create" Button at the top right-ish of the screen, you should pick a name relating to the ticket's goal **Note:** in Jira I believe they are not called Tickets but Issues
2. Remember, there's the Ticket's Title that you typed, but also a name related to the project that is connected to ticket automatically like **SOW-185**
3. Don't Forget! New Tickets go directly to the `Backlog` unless current Sprint is selected inside ticket, before saving new ticket, in which they go to the `TO-DO` swim lane
4. There needs to be an obvious big area for taskContent ie the bulk text area describing the ticket. Look above. Title not editable once created.
5. Summary (required)
6. Description (Accepts Markdown/in the future add along bar above)
7. Assignee
8. Label (I think like feature. Which feature it's part of. Also, you can assign colors to labels)
9. Priority dropdown Lowest, Low, Medium, High, Highest (default is Medium)
10. Sprint
11. Comments (Could have a Title of **Activity** above all comments, as they could add up)
12. Status Button/Drop-down (Done,In-Progress,Blocked{blocked by?}) (required)
13. Link to other ticket (Dropdown/Select other ticket that work/progress is linked to)
14. Blocked by other ticket (Dropdown/Select blocking ticket)
15. Ability to add a `.gif` file to the ticket's Description section. This will also 

#### Creating an Issue Step-by-Step Instructions
Inspired by Jira.. [look](https://www.youtube.com/watch?v=wjyir5KcEgI)
- Click the big blue `Create` Button at the top-right of the screen
- **A Model Opens**
- **Current Project** is already selected, but can change through the dropdown (**required**)
- **Issue Type** is maybe Bug by default, but can change through dropdown to (**required**)
	- **Bug**
	- **Task**
	- **Story**
- **Summary** (required) = Enter a brief phrase on what the **Bug**, **Task**, or **Story** is
- **Description** add all details you can to describe the **Bug/Task/Story**. Added media is good for clarity *(I would like to (Backlog-Feature))*
- **Label** dropdown is a way to group tickets into categories color-coded to easily see from board *((Backlog-Feature))*
- **Attachment** attach a screenshot, video, log file perhaps *((Backlog-Feature))*
- **Assignee** default to you
- Finally, click the **Create** button at the bottom of the new Issue. Your ticket will be put into the project's Backlog (unless specifically )
##### Something like this below, swim lane titles may be different. Also, **NEXT-##** is an auto-generated ticket number, it's like a different identifier besides the Summary title you've given it

| BACKLOG 30 | TO-DO 10 | BLOCKED 2 | IN PROGRESS 12 | IN REVIEW 3 | DONE 88 |
| ---------- | -------- | --------- | -------------- | ----------- | ------- |
| NEXT-87    | NEXT-18  | NEXT-18   | NEXT-18        | NEXT-11     | NEXT-1  |
| NEXT-88    | NEXT-23  |           | NEXT-19        | NEXT-12     | NEXT-2  |
| ...        | ...      | ...       | ...            | ...         | ...     |
