* [Use case 1: Related User Story: US 01.01.01](#1.01.01) Create a task 
* [Use case 2: Related User Story: US 01.01.02](#01.01.02) Max Task Title Validation
* [Use case 3: Related User Story: US 01.01.03](#01.01.03) Max Task Description Validation
* [Use case 4: Related User Story: US 01.02.01](#1.02.01) View Created Tasks 
* [Use case 5: Related User Story: US 01.03.01](#1.03.01) Edit a task
* [Use case 6: Related User Story: US 01.04.01](#1.04.01) Delete a task  
* [Use case 7: Related User Story: US 02.01.01](#2.01.01) Set Task Status
* [Use case 8: Related User Story: US 02.02.01](#2.02.01) Task Status   
* [Use case 9: Related User Story: US 03.01.01](#3.01.01) Create a Profile
* [Use case 10: Related User Story: US 03.02.01](#3.02.01) Edit Profile
* [Use case 11: Related User Story: US 03.03.01](#3.03.01) Retrieve Contact Info  
* [Use case 12: Related User Story: US 04.01.01 & 04.02.01 (combined)](#4.01.01&4.02.01) Search  
* [Use case 13: Related User Story: US 05.01.01](#05.01.01) Task Provider Bidding (Task Provider)
* [Use case 14: Related User Story: US 05.02.01](#05.02.01) View My Bidded Tasks (Task Provider)
* [Use case 15: Related User Story: US 05.03.01](#05.03.01) Notification of Bidding (Task Requester)
* [Use case 16: Related User Story: US 05.04.01](#05.04.01) View Bidded Tasks (Task Requester)
* [Use case 17: Related User Story: US 05.05.01](#05.05.01)View Bids On One Task (Task Requester)
* [Use case 18: Related User Story: US 05.06.01](#05.06.01)Accept Bid (Task Requester)
* [Use case 19: Related User Story: US 05.07.01](#05.07.01)Decline Bid (Task Requester)
* [Use case 20: Related User Story: US 06.01.01](#6.01.01) View my assigned task list (provider)
* [Use case 21: Related User Story: US 06.02.01](#6.02.01) View my assigned Task List (requester)  
* [Use case 22: Related User Story: US 06.03.01](#6.03.01) View Task Details  
* [Use case 23: Related User Story: US 07.01.01](#7.01.01) Change my task status (Done)  
* [Use case 24: Related User Story: US 07.02.01](#7.02.01)   Change my task status (Requested)  
* [Use case 25: Related User Story: US 08.01.01](#8.01.01)  Add task offline  
* [Use case 26: Related User Story: US 08.02.01](#8.02.01)  Edit task offline  
* [Use case 27: Related User Story: US 09.01.01](#9.01.01) Adding Photographs 
* [Use case 28: Related User Story: US 09.02.01](#9.02.01) View Attached Photographs 
* [Use case 29: Related User Story: US 09.03.01](#9.03.01) Photograph Size
* [Use case 30: Related User Story: US 10.01.01](#10.01.01) Adding Location
* [Use case 31: Related User Story: US 10.02.01](#10.02.01) View the location of the task 
* [Use case 32: Related User Story: US 10.03.01](#10.03.01) Showing all the task nearby
* [Use case 33: Related User Story: US 11.01.01](#11.01.01) Block Task Provider
* [Use case 34: Related User Story: US 11.02.01](#11.02.01) Unblock Task Provider
* [Use case 35: Related User Story: US 11.03.01](#11.03.01) Edit Review
* [Use case 36: Related User Story: US 11.04.01](#11.04.01) Review Notification 
* [Use case 37: Related User Story: US 11.05.01](#11.05.01) Add Review (Task Requester)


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

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="01.01.02">**01.01.02**</a>  |
| Name | Max Task Title Validation |
| Participating Actors|Task Requester|
|Goal | The Task title should be at most 30 characters long. |
|Trigger | User enters more than 30 characters while editing or adding a task. |
| Precondition |User has account and is either editing an existing task or adding a new task.|
| Postcondition|The Task title is at most 30 characters long.   |
|Basic Flow|  1. System presents title field helper that tells user of character limit "Title (max 30 characters)" <br/> 2. User is inputting text and is just about to input the 31st character <br/>3. System does not allow user to input the 31st char by not allowing any keyboard input to reflect on the screen. |
|Alternative Flow||
|Exception Flow| |
|Related Artifacts| [Use case 1: US 01.01.01](#1.01.01)|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="01.01.03">**01.01.03**</a>  |
| Name | Max Task Description Validation |
| Participating Actors|Task Requester|
|Goal | The Task Description should be at most 300 characters long. |
|Trigger | User enters more than 300 characters while editing or adding a task. |
| Precondition |User has account and is either editing an existing task or adding a new task.|
| Postcondition|The Task title is at most 300 characters long.   |
|Basic Flow|  1. System presents description field helper that tells user of character limit "Description (max 300 characters)"<br/> 2. User is inputting text and is just about to input the 301st character <br/>3. System does not allow user to input the 301st char by not allowing any keyboard input to reflect on the screen. |
|Alternative Flow||
|Exception Flow| |
|Related Artifacts| [Use case 1: US 01.01.01](#1.01.01)|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.02.01">**1.02.01**</a>  |
| Name |View Created Tasks|
| Participating Actors|Task Requestor.|
|Goal |Display list of task requestor’s posted task requests.|
|Trigger |Task requester selects "View my Tasks option(button).|
| Precondition |None|
| Postcondition|App displays all task requests posted by the requester.<br/>(titles and statuses)|
|Basic Flow|1. Task requester selects UI action item to see list of tasks.<br/>2. System displays list of tasks created by requester.|
|Alternative Flow|*Edit Task*<br/>2.1 Task requester selects a previously <br/>made task and is sent to an edit page (see US 01.03.01)<br/>2.1 Create Task<br/>task requester selects create task and is sent to a task creation page(see US 01.01.01)|
|Exception Flow|*No created tasks*<br/>2.1 Task requester does not have any posted task requests<br/>2.2 System displays a message stating that the user does not have any created tasks|
|Related Artifacts|[Use case 5:US 01.03.01](#1.03.01) and [Use case 1: US 01.01.01](#1.01.01)|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.03.01">**1.03.01**</a>  |
| Name |Edit Created Task|
| Participating Actors|Task Requester|
|Goal |Allow Task requester to edit and save new information about task|
|Trigger |Task Requester selects edit Icon from task requested list (see 01.02.01)|
| Precondition |Task requester has a task request to edit.<br/>This task may not be assigned or done.|
| Postcondition|System saves changes to the task requestor’s task and<br/>returns them to task view page|
|Basic Flow|1. System sends Task requester to a task editor page.<br/>2. System implements [Use Case 01.01.02](#01.01.02) and [Use Case 01.01.03](#01.01.03) while Task requester Edits any of: <br/>&nbsp;&nbsp;2.1 Title<br/>&nbsp;&nbsp;2.2 Description<br/>&nbsp;&nbsp;2.3 Picture<br/>&nbsp;&nbsp;2.4 Location<br/>&nbsp;&nbsp;3.5 Date<br/>3. Task requester selects save changes option.<br/>4. System saves and updates changes and Task requester is returned to the task view page.|
|Alternative Flow|*Task deletion (01.04.01)*<br/>4.1 Task requester selects delete option.<br/>4.2 System deletes the task and returns the Task requester to task view page.<br/>4.3 System returns the user to the updated task view page.|
|Exception Flow|Task not editable<br/>1.1 The system notifies the user that they are unable to edit the task.|
|Related Artifacts|[Use case 4: US 01.02.01](#1.02.01), [Use case 2: US 01.01.02](#01.01.02) and [Use case 3: US 01.01.03](#01.01.03)|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.04.01">**1.04.01**</a>  |
| Name |Task Deletion|
| Participating Actors|Task Requester, Task Bidder|
|Goal |Delete a created task and notify all bidders	|
|Trigger |Task Requester selects the “Delete Task” option from the task requested list (01.02.01)|
| Precondition |Task Requester is on the view task page|
| Postcondition|Task is deleted and all bidders are notified|
|Basic Flow|1. System sends a message to all users who have bid on the task.<br/>2. System deletes task.<br/>Task requester is returned to the task view page(01.02.01).|
|Alternative Flow||
|Exception Flow||
|Related Artifacts|[Use case 4: US 01.02.01](#1.02.01)|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="2.01.01">**2.01.01**</a>  |
| Name |Set Task Status|
| Participating Actors|Task requester or task provider|
|Goal |Display the current status of a task|
|Trigger |1. Task creation (see 01.01.01 create task)<br/>2. Task bid (see US 05.01.01)<br/>3. Task assigned (see US 06.01.01)<br/>4. Task done (see US 07.01.01)|
| Precondition ||
| Postcondition|Task status is updated based on actions taken upon it|
|Basic Flow|A. Task Creation<br/>Upon creating a task, it’s status is automatically set to requested<br/>B. Task Bid<br/>On first task bid, task status is set to bidded by system <br/>c. Task assigned<br/>When a task requester accepts a bid on a task, the system sets the task status to assigned<br/>D. Task Done<br/>When an assigned task is completed, the task requester can set the task status to done|
|Alternative Flow|E. Task not completed<br/>If an assigned task is not completed, the task requester may set the status to requested (see US 07.02.01)|
|Exception Flow||
|Related Artifacts|[Use case 1: US 01.01.01](#1.01.01), [Use case 13: US 05.01.01](#05.01.01), [Use case 20: US 06.01.01](#6.01.01) and [Use case 23: US 07.01.01](#7.01.01) (and [Use case 24: US 07.02.01](#7.02.01))|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="2.02.01">**2.02.01**</a>  |
| Name |Task status|
| Participating Actors|Task Requester or Task Provider|
|Goal |Display task: title, description, status, and lowest bid so far (if any).|
|Trigger |User selects a posted task (see Searching use cases)|
| Precondition |Task is created|
| Postcondition|System displays the current status of the task|
|Basic Flow|1. User selects a displayed task.<br>2. System moves user to a task info page that displays:<br/>&nbsp;&nbsp;2.1 Title<br/>&nbsp;&nbsp;2.2 Description<br/>&nbsp;&nbsp;2.3 Status<br/>&nbsp;&nbsp;2.4 Lowest Bit (if any)|
|Alternative Flow||
|Exception Flow|*Deleted task*<br/>2.1 Task has been deleted in which case the user will be notified and returned to their previous page|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="3.01.01">**3.01.01**</a>  |
| Name |Create a Profile  |
| Participating Actors|Users|
|Goal |Profile created for the user with contact information (email and phone)|
|Trigger | User selects "Sign Up”|
| Precondition |User has a name, an username and contact information (email and phone) |
| Postcondition|An account is made for user with an unique user name and contact information in place.|
|Basic Flow|  1. System provides space for the user to fill in - real name, user name, email, profile photo and phone. <br/>2. User fills in real name, user name, email and phone. User selects 'add a photo' option<br/> &nbsp;&nbsp; 2.1. System gives the user the option to choose a photo. <br/> &nbsp;&nbsp; 2.2. User chooses a photo <br/> &nbsp;&nbsp; 2.3. System brings user back to the 'Sign Up' page with the chosen picture in place. <br/>3. User selects the button "Sign Up”<br/>4. System notifies the user that account/profile is created. <br/>5. System directs user to the main menu with the user already logged in into this specific account, with a selected photo. |
|Alternative Flow|*User Does Not Select a Photo*<br/>2. User fills in real name, user name, email and phone. However, no photo is selected.  <br/>3. User selects the button "Sign Up”<br/>4. System notifies the user that account/profile is created. <br/>5. System directs user to the main menu with the user already logged in into this specific account, with a default photo.  <br/><br/> *User cancels* <br/> 1. System provides space for the user to fill in - real name, user name, email and phone. <br/> 2. User press “Cancel” button <br/> 3. System brings user back to main login page|
|Exception Flow| *Invalid Input exception:*  <br/> 3. User selects the button “Sign Up” <br/> &nbsp;&nbsp; 3.1. System highlights any essential field that is left blank or in wrong format <br/> &nbsp;&nbsp; 3.2. User fills out info and goes back to step 3 <br/><br/>*Unique username exception:* <br/>3. User selects the button “Sign Up” <br/> &nbsp; 3.1. System highlights username field and informs user that the username chosen is not available<br/> &nbsp; 3.2. User picks a username and goes back to step 3 <br/><br/>*Photo Too Big exception:* <br/>2. User fills in real name, user name, email and phone. User selects 'add a photo' option<br/> &nbsp;&nbsp; 2.1. System gives the user the option to choose a photo. <br/> &nbsp;&nbsp; 2.2. User chooses a photo <br/>  &nbsp;&nbsp; 2.3. System brings user back to the 'Sign Up' page and informs the user that the picture is too big and is not under 65536 bytes. <br/> &nbsp;&nbsp; 2.4. User is allowed to choose another photo and goes back to step 2 of basic flow.|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="3.02.01">**3.02.01**</a>  |
| Name |Edit Profile|
| Participating Actors|Users|
|Goal |Contact info and/or profile picture are updated for this specific user.|
|Trigger | User selected the option “Edit Profile”|
| Precondition |User has logged into his/her account and has contact information. |
| Postcondition|User’s account’s contact information and/or profile picture are updated|
|Basic Flow|  1. System provides space for contact info (email and phone number), but not username. <br/>2. User types in new contact information in corresponding fields <br/>3. User selects save. <br/>4. System notifies user about the updated user information and directs user back to main page  |
|Alternative Flow| *User edits profile picture* <br/>2. User types in new contact information in corresponding fields and/or selects profile picture<br/> &nbsp;&nbsp; 2.1. System allows user to select a photo and brings user back to the editing page with the new photo in place. <br/> &nbsp;&nbsp; 2.2. Goes back to step 3 in basic flow. <br/><br/>*User Cancels* <br/> 1. System provides space for contact info (email and phone number), but not username. <br/> 2. User selects back button. <br/> 3. System directs user to previous page.|
|Exception Flow| *Invalid Input*<br/>3. User selects 'save'. <br/> &nbsp;&nbsp; 3.1. System highlights any field that is empty or in the wrong format <br/> &nbsp;&nbsp; 3.2. User edits info and goes back to step 3 <br/><br/>*Photo Too Big exception:* <br/>2. User fills in real name, user name, email and phone. User selects 'add a photo' option<br/> &nbsp;&nbsp; 2.1. System gives the user the option to choose a photo. <br/> &nbsp;&nbsp; 2.2. User chooses a photo <br/>  &nbsp;&nbsp; 2.3. System brings user back to the 'Sign Up' page and informs the user that the picture is too big and is not under 65536 bytes. <br/> &nbsp;&nbsp; 2.4. User is allowed to choose another photo and goes back to step 2 of basic flow.||
|Related Artifacts|[Use case 9: US 03.01.01](#3.01.01) |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="3.03.01">**3.03.01**</a>  |
| Name |Retrieve Contact Info of Shown Username|
| Participating Actors|Users|
|Goal |Retrieve contact information of another user|
|Trigger | User selects another user’s name and selects “Contact Info”.|
| Precondition |Another username is shown to current user |
| Postcondition|User sees another user’s contact info.|
|Basic Flow|  1. System shows the contact info of selected user. <br/> 2. User selects back button. <br/> 3. System brings user back to original view |
|Alternative Flow| |
|Exception Flow| |
|Includes| Includes profile (info) created by the other user in [Use case 9: US 03.01.01](#3.01.01)|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="4.01.01&4.02.01">**4.01.01 & 4.02.01**</a>  |
| Name |Search by Keywords and Show Results|
| Participating Actors|Task Provider|
|Goal |Get all tasks with status 'requested' or 'bidded' that have all the keywords specified|
|Trigger |Task provider pressed the "search" button|
| Precondition |Task provider has keywords typed in the search box.|
| Postcondition|All tasks (with status 'requested' or 'bidded' ) that contain the keywords situated in the search box will be shown to the user in a list.|
|Basic Flow|1. System lists all tasks that have all the keywords specified by the user. Each task has the requester’s username, title, status, lowest bid so far (if any). <br/> 2. User can scroll through the list to see the result and find the needed task   |
|Alternative Flow|*No Search Result*  <br/> 1. There is no result with all of the keywords <br/> &nbsp;&nbsp;  1.1. System indicates there is no result|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="05.01.01">**05.01.01**</a>  |
| Name | Task Provider Bidding|
| Participating Actors|Task Provider|
|Goal |Allow task provider to place a bidding |
|Trigger | User selects a “place bid” button on view task detail window|
| Precondition | There is at least one available(in requested or bidded status) task for bidding.|
| Postcondition| If the task provider made a valid bidding, send the task requester a notification.|
|Basic Flow| 1. A new window will show up and prompts the user to enter a monetary amount. <br/> 2. The user inputs the amount <br/> 3. User selects “place bid” <br/> 4. System updates bid list on task.|
|Alternative Flow| _User declines actions_  <br/> 3.1. The user does not want to enter anything, the user can go back to the view task detail window |
|Exception Flow| |

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="05.02.01">**05.02.01**</a>  |
| Name | View My Bidded Tasks|
| Participating Actors| Task Provider|
|Goal |Showing a list of tasks which are in requested or bidded status with details |
|Trigger | User selects 'view my tasks' |
| Precondition | The user has at least one bidded task with requested or bidded state.|
| Postcondition| If the user has any bidded tasks(on success), they will be displayed in the list with details. |
|Basic Flow|1. System presents the user’s valid bidded tasks, each with its title, requester username, status, lowest bid so far, and the user’s bid. |
|Alternative Flow||
|Exception Flow| _Empty View_ <br/> 1. If the user does not have any bidded task(on failure), a “You currently do not have any valid tasks.” message will be displayed in a new window. |
|Extends| Extends bids from [Use case 13: US 05.01.01](#05.01.01)|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="05.03.01">**05.03.01**</a>  |
| Name | Notification of Bid|
| Participating Actors| Task Requester|
|Goal |The user is notified when a bid is placed on their task.|
|Trigger | Any of the user’s tasks be bid on. |
| Precondition | 1. The user has at least one valid (can be bidded on) task.<br/> 2. A task provider bidded on that task.<br/> |
| Postcondition| |
|Basic Flow| 1. The system will notify the user with a message that a bid has been placed <br/>2. The user can select an “OK” option to close the notification dialog box |
|Alternative Flow| |
|Exception Flow| |
|Extends| Extends bids from [Use case 13: US 05.01.01](#05.01.01)|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="05.04.01">**05.04.01**</a>  |
| Name | View Bidded Tasks |
| Participating Actors| Task Requester |
|Goal |View a list of bidded tasks|
|Trigger | User selects view my bidded tasks |
| Precondition | The user has bidded tasks |
| Postcondition| The user will see a list of his tasks with status “bidded” |
|Basic Flow| 1. User selects “View my bid on tasks” option <br/>2. User will see a list of his tasks with status “bidded” <br/>|
|Alternative Flow||
|Exception Flow| _Empty bid view_  <br/> 2.1 The user will see a window with “You currently do not have any bidded tasks”. |
|Related Artifacts| Bids from [Use case 13: US 05.01.01](#05.01.01)|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="05.05.01">**05.05.01**</a>  |
| Name | View Bids On One Task |
| Participating Actors| Task Requester |
|Goal |User can view a list of bids on one task|
|Trigger | User choose a task from bidded tasks list |
| Precondition | User need to have at least one task in bidded status|
| Postcondition| The user can see the bids on that task |
|Basic Flow| 1. User selects a valid task <br/>2. System presents task title, task description, task location on map, task status and a list of bids on that task with the bidder’s username and monetary amount.|
|Alternative Flow||
|Exception Flow| |
|Extends| [Use case 16: US 05.04.01](#05.04.01)|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="05.06.01">**05.06.01**</a>  |
| Name | Accept Bid |
| Participating Actors| Task Requester |
|Goal | User accepts a bid |
|Trigger | User selects “Accept” on the US 05.05.01 bid list |
| Precondition | There is at least one bid on the task|
| Postcondition| Task’s status  is set to assigned and task provider bidder is notified. |
|Basic Flow| 1. System sends notification to task Provider, sets status of task to "Assigned", and clears any remaining bids on task |
|Alternative Flow||
|Exception Flow| |
|Extends| Extends from [Use case 17: US 05.05.01](#05.05.01)|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="05.07.01">**05.07.01**</a>  |
| Name | Decline Bid |
| Participating Actors| Task Requester |
|Goal | User declines a bid |
|Trigger | The user selects the decline UI action item on the bids list (US 5.05.01) |
| Precondition | There is at least one bid on the task|
| Postcondition|The bid is removed from the task <br/>|
|Basic Flow| 1. The system removes bid from list and updates display. |
|Alternative Flow|  |
|Exception Flow| |
|Extends| Extends from [Use case 17: US 05.05.01](#05.05.01)|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="6.01.01">**6.01.01**</a>  |
| Name | View my assigned task list  |
| Participating Actors| Task Provider|
|Goal |For the task provider to see a list of his/her task that have been assigned |
|Trigger | User selects “View my assigned tasks” |
| Precondition |User has account. (User does not have to have assigned tasks) |
| Postcondition|User will either see a list of his/her tasks in status “Assigned” or, will see an empty screen informing the user they have no assigned tasks currently|
|Basic Flow| 1. System will present a scrollable list of tasks. Each item will show the amount of the accepted bid, the status (either “Assigned” or “Completed”), the name of the requester, and the title of the task. There is also an option to view only those in “Assigned” or “Completed” <br/> 2. User selects “Assigned” <br/> 3. System filters list to only present tasks in status “Assigned”. The system presents a UI similar to 1, except “Assigned” is clearly selected. <br/>4. User selects “Completed” <br/>5. System filters list to only present tasks in status “Completed”. The system presents a UI similar to 1, except “Completed” is clearly selected. |
|Alternative Flow| *View Task*  <br/>3.1 or 5.1 User Selects an item  <br/>3.2 or 5.2 System proceeds to US [06.03.01](#6.03.01)  |
|Exception Flow| *No tasks Assigned* <br/>1.1 System will present blank screen with message telling the user they have no assigned tasks, and presents a button/action to view all unassigned tasks. <br/>1.2 User follows action item. <br/> 1.3 System takes user to US 04.02.01 |


| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="6.02.01">**6.02.01**</a>  |
| Name | View my Task Details|
| Participating Actors|Task Requester|
|Goal |For the task requester to see a list of his/her tasks assigned |
|Trigger | User selects “View my tasks” |
| Precondition |User has account. (User does not have to have assigned tasks)|
| Postcondition|User will either see a list of his/her tasks in status “Assigned” or, will see an empty screen informing the user they have no tasks currently|
|Basic Flow|  1. System will present a scrollable list of tasks. Each item will show the amount of  my bid, the status (either “Assigned” or “Completed”), the name of the requester, and the title of the task. There is also an option to view only those in “Assigned” or “Completed” <br/> 2. User selects “Assigned” <br/> 3. System filters list to only present tasks in status “Assigned”. The system presents a UI similar to 1, except “Assigned” is clearly selected. <br/> 4. User selects “Completed” <br/> 5. System filters list to only present tasks in status “Completed”. The system presents a UI similar to 1, except “Completed” is clearly selected. |
|Alternative Flow| *View Task* <br/> 3.1 or 5.1 User Selects an item <br/>3.2 or 5.2 System proceeds to US 06.03.01|
|Exception Flow| *No tasks Assigned.* <br/> 1.1 System will present blank screen with message telling the user they have no assigned tasks, and presents a button/action to view all unassigned tasks. <br/> 1.2 User follows action item. <br/>1.3 System takes user to US 04.02.01 |
|Related|[Use case 22: US 06.03.01](#6.03.01) and [Use case 12: US 04.01.01 & 04.02.01 (combined)](#4.01.01&4.02.01) |

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="6.03.01">**6.03.01**</a>  |
| Name | View my Task Details|
| Participating Actors|Task Provider|
|Goal |For the task provider to see the details of a task assigned to him/her|
|Trigger | User select a task within the list from  the US  “View my Task list” |
| Precondition |User has account and has tasks under status “Assigned” or “Done”|
| Postcondition|User will be presented with details of the task assigned to him/her |
|Basic Flow| 1. System will present detailed view of task, with  “Title”, “Description”, Requester user name, “Status”, the bid amount, photo (if attached), address(if provided), and geo-location action item (if provided). <br/> 2. User swipes left to close Task details<br/> 3. System presents list where user had originally selected the item.|
|Alternative Flow|*View Requester*<br/> 2.1a. User selects Requester user name <br/> 2.2a System proceeds to US 03.03.01 <br/><br/>  *View Geo-location* <br/> 2.1b. User selects geo-location action item <br/> 2.2b. System proceeds to  US 10.02.01 <br/><br/>  *View Photo (large image)* <br/> 2.1c. User selects image <br/> 2.2c.  System proceeds  to US 09.02.01|
|Exception Flow| |
|Related|[Use case 11: US 03.03.01](#3.03.01),[Use case 31: US 10.02.01](#10.02.01) and [Use case 28: US 09.02.01](#9.02.01) |

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="7.01.01">**7.01.01**</a>  |
| Name | Change my task status to Done|
| Participating Actors|Task Requester|
|Goal |Change task status to “Done” |
|Trigger | User selects “Task” in view from [6.02.01](#6.02.01) (View my assigned tasks) |
| Precondition |User has account and selected task has status 'assigned.'|
| Postcondition|The task selected will now be set with status “Done”    |
|Basic Flow| 1. System will present an action to edit Status with each task listed in US 07.01.01 <br/> 2. User will initiate action item next to Status.<br/> 3. System presents drop down with options of “Done”, “Requested”<br/> 4. User selects “Done” <br/> 5. System lets user know Task was updated and details can be found in the “Done” list view.|
|Alternative Flow|  |
|Exception Flow|  |
|Extends| Extends from [Use case 20: US 06.02.01](#6.02.01)|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="7.02.01">**7.02.01**</a>  |
| Name | Change my task status to Requests|
| Participating Actors|Task Requester|
|Goal |Change task status to “Requested” |
|Trigger | User selects “Task” in view from 6.01.02 (View my assigned tasks)|
| Precondition |User has account and has assigned tasks.|
| Postcondition|The task selected will now be set with status “Requested”    |
|Basic Flow| 1. System will present an action to edit Status with each task listed in US 07.01.01 <br/> 2. User will initiate action item next to Status.<br/> 3. System presents drop down with options of “Done”, “Requested” <br/> 4. User selects “Requested” <br/> 5. System lets user know Task was updated and details can be found in the “Requested” list view and is now open for bids again. |
|Alternative Flow|  |
|Exception Flow|  |
|Extends| Extends from [Use case 20: US 06.02.01](#6.02.01)|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="8.01.01">**8.01.01**</a>  |
| Name | Add task offline  |
| Participating Actors| Task Requester|
|Goal |Add task offline and synced once online |
|Trigger | User selects add task option (US 01.01.01) |
| Precondition |User has account and is currently offline |
| Postcondition|While offline - A task will be created/stored locally When online - task will be updated and synced to online server.|
|Basic Flow|   1. System presents user with flow from [US 01.01.01](#1.01.01)  <br/> 2. User save Task  <br/>3. System present user with message that user is currently offline, but once online the task will be published.    <br/> 4. System presents user with list view US 01.02.01. Newly added task has status of “...”  <br/> 5. User eventually connects  <br/> 6. System creates dialog for customer, letting them know they are syncing the data.  <br/>7. System presents “Success” message when all information is synced.  <br/> 8. System updates status of unpublished tasks to “Requested” |
|Alternative Flow||
|Exception Flow| System was unable to sync data   <br/> 7.1. System present user with message saying an error occurred along with the title of the Task(s) that were unable to be added. |
|Related Artifacts| [Use case 1: US 01.01.01](#1.01.01)|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="8.02.01">**8.02.01**</a>  |
| Name | Edit task offline  |
| Participating Actors| |Task Requester|
|Goal | For a task to be edited while offline and synced once online |
|Trigger | User follows prompt of “Edit Task” in US 01.03.01 |
| Precondition | User has account with tasks created and is currently offline |
| Postcondition|While offline - The edited task will be updated/stored locally When online - task will be updated and synced to online server.|
|Basic Flow| 1.  System presents user with flow from US 01.03.01 but with exception<br/> 2.  User has saved changes to Task <br/> 3.  System present user with message that user is currently offline, but once online the task changed will be published <br/>4.  System presents user with list view US 01.02.01. Any changes are reflected in the list view.  <br/> 5.  User eventually connects <br/> 6.  System creates dialog for customer, letting them know they are syncing the data. <br/>7.  System presents “Success” message when all information is synced. |
|Alternative Flow||
|Exception Flow| System was unable to sync data  <br/> 7.1.  System present user with message saying an error occurred along with the title of the Task(s) that were unable to be edited.  |
|Related Artifacts|[Use case 3: US 01.01.03](#01.01.03)|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="9.01.01">**9.01.01**</a>  |
| Name |Adding Photographs|
| Participating Actors|Task Requester|
|Goal |Allow the task requester to attach photographs to one of their tasks|
|Trigger |1. On creation (see Use case 1: US 01.01.01 task creation)<br/>2. On edit (see case 7: US 02.01.01)<br/>3. Profile creation (see Use case 9: US 03.01.01)|
| Precondition |Task requester is creating or editing a task(see 01.01.01 or 01.03.01)|
| Postcondition|System saves pictures as part of additional details|
|Basic Flow|1. User selects add photograph(s) option.<br/>2. System brings up user’s saved photographs.<br/>3. User selects photographs they want to display.<br/>4. System saves photographs as part of task.|
|Alternative Flow||
|Exception Flow|*Photo size exception* <br/> 3. See 9.03.01. <br/> *Access to photos not granted*<br/>2.1 System prompts user to allow access to photographs<br/>&nbsp;&nbsp;2.1.1If user chooses not to allow, system returns user to the task creation/edit page|
|Related Artifacts|[Use case 1: US 01.01.01](#1.01.01),[Use case 7: US 02.01.01](#2.01.01) and [Use case 5: US 01.03.01](#1.03.01) and [Use case 9: US 03.01.01](#3.01.01)|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="9.02.01">**9.02.01**</a>  |
| Name | View Attached Photographs|
| Participating Actors|User|
|Goal |Allow the task requester or the task provider to view any attached photograph for a task.|
|Trigger | The task requester or the task provider selects the photograph attached to the task. |
| Precondition | The general user have access to attached photographs to the task.|
| Postcondition| Photographs are shown to user|
|Basic Flow|  1.User selects the photograph on the detailed Task UI <br/>2.The user interface change from provider view Task/requester view Task to provider view Task Photo/requester view Task Photo which only display the task title and the photo. |
|Alternative Flow| |
|Exception Flow|If there is no photograph for this task there will be no reaction by selecting the blank photo field since it was optional when task Requester create a task.|
|Related Artifacts|  [Use case 27: US 09.01.01](#9.01.01)  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="9.03.01">**9.03.01**</a>  |
| Name |Photo size|
| Participating Actors|Users and Sys admin|
|Goal |All uploaded photographs under 65536 bytes in size|
|Trigger |A Task requester adds photograph(s) (see US 09.01.01)|
| Precondition |A task requester attempts to add photographs to a task|
| Postcondition|Photographs of specified size or under may be added|
|Basic Flow|1. System receives photograph(s)<br/>2. Photo is saved <br/> 3.User returns to previous page|
|Alternative Flow||
|Exception Flow|2. Photo is over limit. 3. User returns to previous page with the option to select another photograph.|
|Related Artifacts|  [Use case 27: US 09.01.01](#9.01.01)  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="10.01.01">**10.01.01**</a>  |
| Name |Adding Location|
| Participating Actors|The Task Requester|
|Goal |Allow Task Requester to specify a geo location to one of their tasks|
|Trigger |1. On creation (see US 01.01.01 task creation--- Basic flow 2)<br/> 2.On edit (see Use case 5: US 01.03.01 --- Basic flow 2.4)|
| Precondition |User is trying to create a new task or to edit a exist task.|
| Postcondition|System saves the location as part of additional details.|
|Basic Flow|1.User selects the blank with the hint “Address/Location(optional)” to input their location or edit an existing one.<br/>2. System recognize what the user typed or changed in the blank after user selects the add/edit button.<br/>3.System save the original address or save the changes as the part of the task’s details.<br/>4.System recognize and save the information of location, it will show the detail of the location on the mini-map.|
|Alternative Flow|1. User selects the mini-map directly to show the information about his/her location.<br/>2.The system recognizes and save the information as the part of the task’s details after user selects the add/edit button.|
|Exception Flow|1. User enters an invalid location. 2. Interface pops a message “Address not found."|
|Extends|Extends from [Use case 1: US 01.01.01](#1.01.01) and [Use case 5: US 01.03.01](#1.03.01)|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="10.02.01">**10.02.01**</a>  |
| Name |View the location of the task|
| Participating Actors|Task requester or Task provider|
|Goal |Allow the task requester or provider to check the location of the task in a new interface.|
|Trigger |User selects the map when viewing a task.|
| Precondition |The user is currently viewing a task.|
| Postcondition||
|Basic Flow|1. User selects the map on the view page.<br/>2. System shows the enlarged map which has the location graphically and a textual location address.|
|Alternative Flow|1. User can also select the mini-map directly to show the information about his/her location.<br/>2.The system will still recognize and save the information as the part of the task’s details after user selects add/edit .|
|Exception Flow|If there is no information of the location for this task then there will be no informations will be shown in this interface except the title of the task.|
|Related Artifacts|[Use case 30: US 10.01.01](#10.01.01)|


| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="10.03.01">**10.03.01**</a>  |
| Name |Showing tasks nearby|
| Participating Actors|Task provider|
|Goal |Show all tasks nearby the task provider within 5 km|
|Trigger |Task provider selects the location icon which located at the bottom line|
| Precondition ||
| Postcondition|All tasks within 5km are shown.|
|Basic Flow|1.  System shows all tasks within 5km on map with user’s current location as the centre.<br/>2. User can select a task by selecting it in the map and it will change the interface to the information of the task.|
|Alternative Flow||
|Exception Flow||
|Related Artifacts|[Use case 30: US 10.01.01](#10.01.01)|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="11.01.01">**11.01.01**</a>  |
| Name | Block Task Provider |
| Participating Actors|Task Requester|
|Goal |Block task provider (disallow them to bid on tasks posted by current user.)|
|Trigger | User selects “Block” on UI showing Task Requestors Info. |
| Precondition |User has account; |
| Postcondition|The Blocked Task Provider is listed as “Blocked” for that Task Requester    |
|Basic Flow|  1. System presents user with action item in UI to block a user when looking at that task providers information. <br/>2. User selects “Block” <br/>3. System present user with message that Task Provider is now blocked. <br/> 4. System updates UI for blocked Task Provider to indicate they are blocked. |
|Alternative Flow||
|Exception Flow| |
|Related Artifacts| [Use case 34: US 11.02.01](#11.02.01) and profile from [Use case 9: US 03.01.01](#3.01.01)|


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
|Related Artifacts| [Use case 33: US 11.01.01](#11.01.01) and profile from [Use case 9: US 03.01.01](#3.01.01)|


| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="11.03.01">**11.03.01**</a>  |
| Name | Edit a Review |
| Participating Actors|Task Requester|
|Goal |Task requester have the edit review of a Task Provider updated in the system |
|Trigger | User selects UI action item next to Task Provider user name on Details Task View of one of their Tasks that is in “Done” status.  |
| Precondition |User has account, and user has a task in “Done” status with an existing review. |
| Postcondition| User review is updated.    |
|Basic Flow|  1. User enters new review into the comment field and adjust rating <br/> 2. User selects “Save” <br/>  3. System refreshes Review UI with new text edits and rating edits. |
|Alternative Flow|2. User selects the cancel option and is returned to previous page.|
|Exception Flow| |
|Related Artifacts|[Use case 37: US 11.05.01](#11.05.01)|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="11.04.01">**11.04.01**</a>  |
| Name | Review Notification |
| Participating Actors|Task Provider|
|Goal |For the Task Provider to be notified of a new “Review” |
|Trigger |A Task Requester updates/saves a review against the “Task Provider”|
| Precondition |Task Provider was assigned to a Task, and that Task had been set to “Done” |
| Postcondition|Task Requester is notified of the review.  |
|Basic Flow| 1. System presents user with message indicating they have been reviewed. <br/>2. User selects message. <br/>3. System redirects user to the review.|
|Alternative Flow|  *Ignore Notification* <br/>2.1 User swipes notification aside. |
|Exception Flow| |
|Extends| Extends from [Use case 35: US 11.03.01](#11.03.01) and [Use case 37: US 11.05.01](#11.05.01) |

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="11.05.01">**11.05.01**</a>  |
| Name | Add Review |
| Participating Actors| Task Requester |
|Goal | User can give a rating and review to the task provider|
|Trigger | User can select the “Rate The Provider” option.|
| Precondition | The task is done |
| Postcondition| Review and rating will be posted with the average rating and the total number of review as numbers beside the user's name.|
|Basic Flow| 1. The user selects the “Rate The Provider” option.  <br/> 2. The system presents the user with UI to rate and add a comment review (maximum: 300 char) <br/> 3. The user enters review and rating <br/> 4. The user selects save.  <br/> 5. The system refreshes the UI with the new rating saved <br/>|
|Alternative Flow| *User Cancels* <br/> 2. User selects the 'back' option and is redirected to the previous page. <br/> *No rating* <br/> 4.1 The user saves without a rating <br/> 4.2 The system notifies the user to have a rating. |
|Exception Flow| |
|Related Artifacts|[Use case 35: US 11.03.01](#11.03.01) |