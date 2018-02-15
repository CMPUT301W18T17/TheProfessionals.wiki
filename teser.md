
| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="6.02.01">**6.02.01**</a>  |
| Name | Task Requester |
| Participating Actors|Task Requester|
|Goal |For the task status to be set to “Requested” and reopen it for bidding. |
|Trigger | User selects “Task” in view from 6.01.02 (View my assigned tasks)|
| Precondition |User has account. (User does not have to have assigned tasks)|
| Postcondition|The task selected will now be set with status “Requested” and open for bidding.    |
|Basic Flow|  1.  User will select task from list of tasks in US 06.01.01 <br/>2.  System will present detailed view of task, with  “Title”, “Description”, Requester user name, the bid amount, photo (if attached), address(if provided), and geo-location action item (if provided). There is an action item listed next to to “Status” <br/>3.  User will initiate action item next to Status. <br/>4.  System presents drop down with options of “Done”, “Requested” <br/>4.  User selects “Requested” <br/>5.  System will change status of Task and present details in view mode.  |
|Alternative Flow||
|Exception Flow| |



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

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="7.02.01">**7.02.01**</a>  |
| Name | Change my task status|
| Participating Actors|Task Requester|
|Goal |For the task status to be set to “Done” |
|Trigger | User selects “Task” in view from 6.01.02 (View my assigned tasks) |
| Precondition |User has account. (User does not have to have assigned tasks)|
| Postcondition|The task selected will now be set with status “Done”    |
|Basic Flow| 1.  User will select task from list of tasks in US 06.01.01   <br/> 2.  System will present detailed view of task, with  “Title”, “Description”, Requester user name, the bid amount, photo (if attached), address(if provided), and geo-location action item (if provided). There is an action item listed next to to “Status”  <br/> 3.  User will initiate action item next to Status  <br/> 4.  System presents drop down with options of “Done”, “Requested”  <br/> 4.  User selects “Done”  <br/> 5.  System will change status of Task and present details in view mode. |
|Alternative Flow|  |
|Exception Flow|  |