
| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="6.02.01">**6.02.01**</a>  |
| Name | View my assigned Task List (requester) |
| Participating Actors|Task Requester|
|Goal |For the task requester to see a list of his/her tasks that have been assigned or done. |
|Trigger | User selects “View my assigned Tasks” action item |
| Precondition |User has account. (User does not have to have assigned tasks)|
| Postcondition|User will either see a list of his/her tasks in status “Assigned” or, will see an empty screen informing the user they have no tasks currently|
|Basic Flow|  1. System will present a scrollable list of tasks. Each item will show the amount of  the accepted bid, the status (either “Assigned” or “Completed”), the name of the requester, and the title of the task. There is also an option to view only those in “Assigned” or “Completed” <br/>2. User selects “Assigned” <br/>3. System filters list to only present tasks in status “Assigned”. The system presents a UI similar to 1, except “Assigned” is clearly selected. <br/>4. User selects “Completed” <br/>5. System filters list to only present tasks in status “Completed”. The system presents a UI similar to 1, except “Completed” is clearly selected. |
|Alternative Flow|*View Task*  <br/>3.1 or 5.1 User Selects an item   <br/> 3.2 or 5.2 System proceeds to US 06.03.01|
|Exception Flow| *No tasks Assigned*   <br/>  1.1 System will present blank screen with message telling the user they have no assigned tasks, and presents a button/action to view all unassigned tasks.    <br/> 1.2 User follows action item.    <br/>1.3 System takes user to US 04.02.01   <br/>  <br/>*No tasks Completed*   <br/>1.1 System will present blank screen with message telling the user they have no completed tasks, and presents a button/action to view all assigned tasks.     <br/> 1.2 User follows action item.    <br/>1.3 System takes user to US 04.02.01 |



| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="6.03.01">**6.03.01**</a>  |
| Name | View my Task Details|
| Participating Actors|Task Provider|
|Goal |For the task provider to see the details of a task assigned to him/her |
|Trigger | User select a task within the list from the US “View my Task list” |
| Precondition |User has account and has tasks under status “Assigned” or “Done”|
| Postcondition|User will be presented with details of the task assigned to him/her|
|Basic Flow|  1. System will present detailed view of task, with  “Title”, “Description”, Requester user name, “Status”, the bid amount, photo (if attached), address(if provided), and geo-location action item (if provided). <br/>  2. User swipes left to close Task details <br/>  3. System presents list where user had originally clicked the item. |
|Alternative Flow|*View Requester*  <br/> 2.1a. User clicks Requester user name  <br/>2.2a System proceeds to US 03.03.01 <br/><br/>*View Geo-location*  <br/>2.1b. User selects geo-location action item  <br/> 2.2b. System proceeds to  US 10.02.01<br/><br/>*View Photo*  <br/>2.1c. User clicks on image  <br/>2.2c.  System proceeds  to US 09.02.01  |
|Exception Flow|  |



| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="7.01.01">**7.01.01**</a>  |
| Name | Change my task status|
| Participating Actors|Task Requester|
|Goal |For the task status to be set to “Done” |
|Trigger | User selects “Task” in view from 6.01.02 (View my assigned tasks) |
| Precondition |User has account. (User does not have to have assigned tasks)|
| Postcondition|The task selected will now be set with status “Done”    |
|Basic Flow| 1.  User will select task from list of tasks in US 06.01.01   <br/> 2.  System will present detailed view of task, with  “Title”, “Description”, Requester user name, the bid amount, photo (if attached), address(if provided), and geo-location action item (if provided). There is an action item listed next to to “Status”  <br/> 3.  User will initiate action item next to Status  <br/> 4.  System presents drop down with options of “Done”, “Requested”  <br/> 4.  User selects “Done”  <br/> 5.  System will change status of Task and present details in view mode. |
|Alternative Flow|  |
|Exception Flow|  |