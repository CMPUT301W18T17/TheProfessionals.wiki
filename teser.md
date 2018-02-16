
| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="11.01.01">**11.01.01**</a>  |
| Name | Block Task Provider |
| Participating Actors|Task Requester|
|Goal |For a Task Provider to be blacklisted by action of the Task Requester and be unable to bid on any projects related to that Task Requester.  |
|Trigger | User selects “Block” on UI showing Task Requestors Info. |
| Precondition |User has account|
| Postcondition|The Blocked Task Provider is listed as “Blocked” for that Task Requester    |
|Basic Flow|  1. System presents user with action item in UI to block a user when looking at that task providers information. <br/>2. User selects “Block” <br/>3. System present user with message that Task Provider is now blocked. <br/> 4. System updates UI for blocked Task Provider to indicate they are blocked. |
|Alternative Flow||
|Exception Flow| |


| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="11.02.01">**11.02.01**</a>  |
| Name | Unblock Task Provider |
| Participating Actors|Task Requester|
|Goal |For a Task Provider to remove the block against a Task provider  |
|Trigger |User selects “Unblock” on UI showing Task Requestors Info. |
| Precondition |User has account and task provider has been previously blocked|
| Postcondition|The Blocked Task Provider is no longer listed as “Blocked”  |
|Basic Flow|  1.  System presents user with action item in UI to unblock a user when looking at that task providers information.  <br/> 2. User selects “Unblock”  <br/>3. System present user with message that Task Provider is no longer blocked.  <br/>4. System updates UI for blocked Task Provider to indicate they are no longer blocked. |
|Alternative Flow||
|Exception Flow| |


| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="11.01.01">**11.01.01**</a>  |
| Name | Block Task Provider |
| Participating Actors|Task Requester|
|Goal |For a Task Provider to be blacklisted by action of the Task Requester and be unable to bid on any projects related to that Task Requester.  |
|Trigger | User selects “Block” on UI showing Task Requestors Info. |
| Precondition |User has account|
| Postcondition|The Blocked Task Provider is listed as “Blocked” for that Task Requester    |
|Basic Flow|  1. System presents user with action item in UI to block a user when looking at that task providers information. <br/>2. User selects “Block” <br/>3. System present user with message that Task Provider is now blocked. <br/> 4. System updates UI for blocked Task Provider to indicate they are blocked. |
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

[Edit User Profile](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Edit%20User%20Profile.png)

[Login Page](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Edit%20User%20Profile.png)

[My User Profile](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Edit%20User%20Profile.png)

[Other User Profile](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Other%20User%20Profile.png)

[Provider Assigned List](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20Assigned%20List%20(one%20task).png)

[Provider Bid On Task](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20Assigned%20List%20(one%20task).png)

[Provider Main Interface (no tasks)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20Main%20Interface%20(no%20tasks).png)

[Provider Main Interface (one task)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20Main%20Interface%20(one%20task).png)

[Provider Search Results (one result)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20Search%20Results%20(one%20result).png)

[Provider Search Tasks](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20Search%20Tasks.png)

[Provider Task Map (no tasks)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20Task%20Map%20(no%20tasks).png)

[Provider Task Map (one task)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20Task%20Map%20(one%20task).png)

[Provider View Task (assigned)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20View%20Task%20(assigned).png)

[Provider View Task (bidded)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20View%20Task%20(bidded).png)

[Provider View Task (my bid)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20View%20Task%20(my%20bid).png)

[Provider View Task (requested)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20View%20Task%20(requested).png)

[Provider View Task Location](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20View%20Task%20Location.png)

[Provider View Task Photo](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Provider%20View%20Task%20Photo.png)

[Requester Accept Bid](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20Accept%20Bid.png)

[Requester Add Task](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20Add%20Task.png)

[Requester Assigned Task List (one task)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20Assigned%20Task%20List%20(one%20task).png)

[Requester Bidded Task List (one task)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20Bidded%20Task%20List%20(one%20task).png)

[Requester Delete Bid](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20Delete%20Bid.png)

[Requester Delete Task](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20Delete%20Task.png)

[Requester Edit Task](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20Edit%20Task.png)

[Requester Interface Main (no tasks)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20Interface%20Main%20(no%20tasks).png)

[Requester Interface Main (one task)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20Interface%20Main%20(one%20task).png)

[Requester Set Task Status (done)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20Set%20Task%20Status%20(done).png)

[Requester Set Task Status (requested)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20Set%20Task%20Status%20(requested).png)

[Requester View Task (assigned)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20View%20Task%20(assigned).png)

[Requester View Task (done)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20View%20Task%20(done).png)

[Requester View Task (no bids)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20View%20Task%20(no%20bids).png)

[Requester View Task (one bid)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20View%20Task%20(one%20bid).png)

[Requester View Task Location.png](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20View%20Task%20Location.png)

[Requester View Task Photo](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Requester%20View%20Task%20Photo.png)

[Sign Up](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/Mockup%20PNGs/Sign%20Up.png)
