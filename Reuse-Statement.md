* Credit for code adapted from outside sources.
| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.01.01">**1.01.01**</a>  |
| Name |Create a task  |
| Participating Actors|Task Requester|
|Goal |Post a task request with name, description, location, date, <br/> and photographs(optional).|
|Trigger | User selects “Add a task” option(button).|
| Precondition |Task Requester has an account and wants to create a task. |
| Postcondition|A task is created with status “Requested”.|
|Basic Flow|1. System provides space for task requester to enter <br/>“Title”, “Description”, “Location”, “Date”  and UI to add a photo. <br/>2. System implements [Use Case 2](#01.01.02) and [Use Case 3](#01.01.03) while Task requester enters Title, Description, Location, and Date<br/>3. Task requester selects “Add Task” button.<br/>4. System notifies task requester that Task is successfully created <br/>and task requester is redirected back to Task List view|
|Alternative Flow|2.1 Task requester selects “Add photo”<br/>2.2 System shows native android UI for adding photo<br/>2.3 Task requester selects photo and follows the native prompts to add it.<br/>2.4 System shows UI for entering fields with photo shown|
|Exception Flow|*Essential field exception:*<br/>3.1 System notifies task requester which essential field must be filled out.<br/>3.2 Ask requester fills out Information|
|Includes| [Use Case 2](#01.01.02) and [Use Case 3](#01.01.03)|