* [Use Case 01.01.01](#1.01.01) Create a task 
* [Use Case 01.01.02](#01.01.02) Max Task Title Validation
* [Use Case 01.01.03](#01.01.03) Max Task Description Validation
* [Use Case 01.02.01](#1.02.01) View Created Tasks 
* [Use Case 01.03.01](#1.03.01) Edit a task
* [Use Case 01.04.01](#1.04.01) Delete a task  
* [Use Case 02.01.01](#2.01.01) Set Task Status
* [Use Case 02.02.01](#2.02.01) Task Status   
* [Use Case 03.01.01](#3.01.01) Create a Profile
* [Use Case 03.02.01](#3.02.01) Edit Profile
* [Use Case 03.03.01](#3.03.01) Retrieve Contact Info  
* [Use Case 04.01.01 & 04.02.01 (combined)](#4.01.01&4.02.01) Search  
* [Use Case 05.01.01](#05.01.01) Task Provider Bidding (Task Provider)
* [Use Case 05.02.01](#05.02.01) View My Bidded Tasks (Task Provider)
* [Use Case 05.03.01](#05.03.01) Notification of Bidding (Task Requester)
* [Use Case 05.04.01](#05.04.01) View Bidded Tasks (Task Requester)
* [Use Case 05.05.01](#05.05.01)View Bids On One Task (Task Requester)
* [Use Case 05.06.01](#05.06.01)Accept Bid (Task Requester)
* [Use Case 05.07.01](#05.07.01)Decline Bid (Task Requester)
* [Use Case 06.01.01](#6.01.01) View my assigned task list (provider)
* [Use Case 06.02.01](#6.02.01) View my assigned Task List (requester)  
* [Use Case 06.03.01](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/US%2006.03.01.md) View Task Details  
* [Use Case 07.01.01](#7.01.01) Change my task status (Done)  
* [Use Case 07.02.01](#7.02.01)   Change my task status (Requested)  
* [Use Case 08.01.01](#8.01.01)  Add task offline  
* [Use Case 08.02.01](#8.02.01)  Edit task offline  
* [Use Case 09.01.01](#9.01.01) Adding Photographs 
* [Use Case 09.02.01](#9.02.01) View Attached Photographs 
* [Use Case 09.03.01](#9.03.01) Photograph Size
* [Use Case 10.01.01](#10.01.01) Adding Location
* [Use Case 10.02.01](#10.02.01) View the location of the task 
* [Use Case 10.03.01](#10.03.01) Showing all the task nearby
* [Use Case 11.01.01](#11.01.01) Block Task Provider
* [Use Case 11.02.01](#11.02.01) Unblock Task Provider
* [Use Case 11.03.01](#11.03.01) Edit Review
* [Use Case 11.04.01](#11.04.01) Review Notification 
* [Use Case 11.05.01](#11.05.01) Add Review (Task Requester)


| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.01.01">**1.01.01**</a>  |
| Name |Create a task  |
| Participating Actors|Task Requester|
|Goal |Post a task request with name, description, location, date, <br/> and photographs(optional).|
|Trigger | User selects “Add a task” option(button).|
| Precondition |Task Requester has an account and wants to create a task. |
| Postcondition|A task is created with status “Requested”.|
|Basic Flow|1. System provides space for task requester to enter <br/>“Title”, “Description”, “Location”, “Date”  and UI to add a photo. <br/>2. System implements [Use Case 01.01.02](#01.01.02) and [Use Case 01.01.03](#01.01.03) while Task requester enters Title, Description, Location, and Date<br/>3. Task requester selects “Add Task” button.<br/>4. System notifies task requester that Task is successfully created <br/>and task requester is redirected back to Task List view|
|Alternative Flow|2.1 Task requester clicks “Add photo”<br/>2.2 System shows native android UI for adding photo<br/>2.3 Task requester selects photo and follows the native prompts to add it.<br/>2.4 System shows UI for entering fields with photo shown|
|Exception Flow|*Essential field exception:*<br/>3.1 System notifies task requester which essential field must be filled out.<br/>3.2 Ask requester fills out Information|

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

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.02.01">**1.02.01**</a>  |
| Name |View Created Tasks|
| Participating Actors|Task Requestor.|
|Goal |Display list of task requestor’s posted task requests.|
|Trigger |Task requester selects "View my Tasks option(button).|
| Precondition |None|
| Postcondition|App displays all task requests posted by the requester.<br/>(titles and statuses)|
|Basic Flow|1. Task requester requests list of tasks.<br/>2. System displays list of tasks created by requester.|
|Alternative Flow|*Edit Task*<br/>2.1 Task requester selects a previously <br/>made task and is sent to an edit page (see US 01.03.01)<br/>2.1 Create Task<br/>task requester selects create task and is sent to a task creation page(see US 01.01.01)|
|Exception Flow|*No created tasks*<br/>2.1 Task requester does not have any posted task requests<br/>2.2 System displays a message stating that the user does not have any created tasks|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.03.01">**1.03.01**</a>  |
| Name |Edit Created Task|
| Participating Actors|Task Requester|
|Goal |Allow Task requester to edit and save new information about task|
|Trigger |Task Requester selects a task from their task view page (see 01.02.01)|
| Precondition |Task requester has a task request to edit.<br/>This task may not be assigned or done.|
| Postcondition|System saves changes to the task requestor’s task and<br/>returns them to task view page|
|Basic Flow|1. Task Requester selects a task they have created.<br/>2. System sends Task requester to a task editor page.<br/>3. System implements [Use Case 01.01.02](#01.01.02) and [Use Case 01.01.03](#01.01.03) while Task requester Edits any of: <br/>&nbsp;&nbsp;3.1 Title<br/>&nbsp;&nbsp;3.2 Description<br/>&nbsp;&nbsp;3.3 Picture<br/>&nbsp;&nbsp;3.4 Location<br/>&nbsp;&nbsp;3.5 Date<br/>4. Task requester selects save changes option.<br/>5. System saves and updates changes and Task requester is returned to the task view page.|
|Alternative Flow|*Task deletion (01.04.01)*<br/>3.1 Task requester selects delete option.<br/>3.2 System deletes the task and returns the Task requester to task view page.<br/>3.3 System returns the user to the updated task view page.|
|Exception Flow|Task not editable<br/>1.1 The system notifies the user that they are unable to edit the task.|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.04.01">**1.04.01**</a>  |
| Name |Task Deletion|
| Participating Actors|Task Requester, Task Bidder|
|Goal |Delete a created task and notify all bidders	|
|Trigger |Task Requester selects the “Delete Task” option from the edit task page (01.03.01)|
| Precondition |Task Requester is on the edit task page and the status is not set to “assigned”|
| Postcondition|Task is deleted and all bidders are notified|
|Basic Flow|1. System sends a message to all users who have bid on the task.<br/>2. System deletes task.<br/>Task requester is returned to the task view page(01.01.01).|
|Alternative Flow||
|Exception Flow||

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
|Trigger | Clicked on "Sign Up” button|
| Precondition |User has a name, an username and contact information (email and phone) |
| Postcondition|An account is made for user with an unique user name and contact information in place.|
|Basic Flow|  1. System provides space for the user to fill in - real name, user name, email, profile photo and phone. <br/>2. User fills in real name, user name, email and phone. User clicks on 'add a photo' option<br/> &nbsp;&nbsp; 2.1. System gives the user the option to choose a photo. <br/> &nbsp;&nbsp; 2.2. User chooses a photo <br/> &nbsp;&nbsp; 2.3. System brings user back to the 'Sign Up' page with the chosen picture in place. <br/>3. User selects the button "Sign Up”<br/>4. System notifies the user that account/profile is created. <br/>5. System directs user to the main menu with the user already logged in into this specific account, with a selected photo. |
|Alternative Flow|*User Does Not Select a Photo*<br/>2. User fills in real name, user name, email and phone. However, no photo is selected.  <br/>3. User selects the button "Sign Up”<br/>4. System notifies the user that account/profile is created. <br/>5. System directs user to the main menu with the user already logged in into this specific account, with a default photo.  <br/><br/> *User cancels* <br/> 1. System provides space for the user to fill in - real name, user name, email and phone. <br/> 2. User press “Cancel” button <br/> 3. System brings user back to main login page|
|Exception Flow| *Invalid Input exception:*  <br/> 3. User selects the button “Sign Up” <br/> &nbsp;&nbsp; 3.1. System highlights any essential field that is left blank or in wrong format <br/> &nbsp;&nbsp; 3.2. User fills out info and goes back to step 3 <br/><br/>*Unique username exception:* <br/>3. User selects the button “Sign Up” <br/> &nbsp; 3.1. System highlights username field and informs user that the username chosen is not available<br/> &nbsp; 3.2. User picks a username and goes back to step 3 <br/><br/>*Photo Too Big exception:* <br/>2. User fills in real name, user name, email and phone. User clicks on 'add a photo' option<br/> &nbsp;&nbsp; 2.1. System gives the user the option to choose a photo. <br/> &nbsp;&nbsp; 2.2. User chooses a photo <br/>  &nbsp;&nbsp; 2.3. System brings user back to the 'Sign Up' page and informs the user that the picture is too big and is not under 65536 bytes. <br/> &nbsp;&nbsp; 2.4. User is allowed to choose another photo and goes back to step 2 of basic flow.|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="3.02.01">**3.02.01**</a>  |
| Name |Edit Profile|
| Participating Actors|Users|
|Goal |Contact info and/or profile picture are updated for this specific user.|
|Trigger | User selected the option “Edit Profile”|
| Precondition |User has logged into his/her account and has contact information. |
| Postcondition|User’s account’s contact information and/or profile picture are updated|
|Basic Flow|  1. System provides space for contact info (email and phone number), but not username. <br/>2. User types in new contact information in corresponding fields <br/>3. User clicks “SAVE” button <br/>4. System notifies user about the updated user information and directs user back to main page  |
|Alternative Flow| *User edits profile picture* <br/>2. User types in new contact information in corresponding fields and/or clicks on profile picture<br/> &nbsp;&nbsp; 2.1. System allows user to select a photo and brings user back to the editing page with the new photo in place. <br/> &nbsp;&nbsp; 2.2. Goes back to step 3 in basic flow. <br/><br/>*User Cancels* <br/> 1. System provides space for contact info (email and phone number), but not username. <br/> 2. User selects back button. <br/> 3. System directs user to previous page.|
|Exception Flow| *Invalid Input*<br/>3. User clicks “SAVE” button <br/> &nbsp;&nbsp; 3.1. System highlights any field that is empty or in the wrong format <br/> &nbsp;&nbsp; 3.2. User edits info and goes back to step 3 <br/><br/>*Photo Too Big exception:* <br/>2. User fills in real name, user name, email and phone. User clicks on 'add a photo' option<br/> &nbsp;&nbsp; 2.1. System gives the user the option to choose a photo. <br/> &nbsp;&nbsp; 2.2. User chooses a photo <br/>  &nbsp;&nbsp; 2.3. System brings user back to the 'Sign Up' page and informs the user that the picture is too big and is not under 65536 bytes. <br/> &nbsp;&nbsp; 2.4. User is allowed to choose another photo and goes back to step 2 of basic flow.||

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="3.03.01">**3.03.01**</a>  |
| Name |Retrieve Contact Info of Shown Username|
| Participating Actors|Users|
|Goal |Retrieve contact information of another user|
|Trigger | User clicks on another user’s profile picture or name and selects “Contact Info”.|
| Precondition |Another username is shown to current user |
| Postcondition|User sees another user’s contact info.|
|Basic Flow|  1. System shows the contact info of selected user. <br/> 2. User selects back button. <br/> 3. System brings user back to original view |
|Alternative Flow| |
|Exception Flow| |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="4.01.01&4.02.01">**4.01.01 & 4.0201**</a>  |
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
|Trigger | User click a “place bid” button on view task detail window|
| Precondition | There is at least one available(in requested or bidded status) task for bidding.|
| Postcondition| If the task provider made a valid bidding, send the task requester a notification.|
|Basic Flow| 1. After view the task detail <br/>2. The user clicks on the “Place Bid” button. <br/> 3. A new window will show up and prompts the user to enter a monetary amount. <br/> 4. If the user click “place bid” button: <br/> &nbsp;&nbsp; 4.1. If the user input value is valid, then post it(add it to the list in US 05.02.01) <br/> 5. If the user clicks "go back" button, then abandon the current situation and go back <br/>|
|Alternative Flow| 1. If the user does not want to enter anything, the user can go back to the view task detail window |
|Exception Flow| 1. If the user input value is not convertible to a number, abandon it and prompts the user to enter a new value <br/> 2. If the user input value is equal or higher than the current bid value, abandon it and prompts the user to enter a new value<br/>|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="05.02.01">**05.02.01**</a>  |
| Name | View My Bidded Tasks|
| Participating Actors| Task Provider|
|Goal |Showing a list of tasks which are in requested or bidded status with details |
|Trigger | User click a view my tasks button. |
| Precondition | The user has at least one bidded task with requested or bidded state.|
| Postcondition| If the user has any bidded tasks(on success), they will be displayed in the list with details. |
|Basic Flow| 1. User clicks a view my tasks button <br/>2. System pick and display the user’s valid bidded tasks(whatever the bid is got refused by the requester or not and task with “requested” status will show up in the list first then those “bidded” ones), each with its title, requester username, status, lowest bid so far, and the user’s bid. <br/> &nbsp;&nbsp; 2.1. If the user clicks one of the tasks in the list, a detailed description with the task’s title, description, location on the map, status, task requester username, task requester profile, lowest bid so far, and the user’s bid will show up. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1.1 If the bid did not get refused by the requester, there will be a “cancel” button, so the provider can cancel the bidding and the requester will be informed(Before the requester accepts it). <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1.2. If the user’s bid is not the lowest anymore, the user will be notified(the lowest bid will be displayed in red, send a notification etc.) and the user is allowed to change the monetary amount. <br/> |
|Alternative Flow| 1. User can choose how to sort those tasks(By name, date, price…) |
|Exception Flow| 1. If the user does not have any bidded task(on failure), a “You currently do not have any valid tasks.” message will be displayed in a new window. <br/> 2. If the user input value is not convertible to a number, abandon it and prompts the user to enter a new value<br/>|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="05.03.01">**05.03.01**</a>  |
| Name | Notification of Bidding|
| Participating Actors| Task Requester|
|Goal |If any task provider makes a bidding on any of the user’s task, the user will be notified.|
|Trigger | Any of the user’s task be bidded. |
| Precondition | 1. The user has at least one valid(can be bidded on) task.<br/> 2. A task provider bidded on that task.<br/> |
| Postcondition| |
|Basic Flow| 1. The user will be notified after a task provider makes bidding <br/>2. There will be three options for the user: <br/> &nbsp;&nbsp; 2.1. The user can click a “OK” option to close the notification dialog box and make decision later <br/> &nbsp;&nbsp; 2.2. The user can click a “Confirm” option to accept the bid directly (this will lead to the task’s status change to “assigned”).<br/> &nbsp;&nbsp; 2.3. The user can click a “Decline” option to decline the bid directly(if there is no other bidding, the task’s status will be change to “requested”)<br/>|
|Alternative Flow| |
|Exception Flow| |

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="05.04.01">**05.04.01**</a>  |
| Name | View Bidded Tasks |
| Participating Actors| Task Requester |
|Goal |View a list of bidded tasks|
|Trigger | User click a view my bidded tasks button |
| Precondition | The user has bidded tasks |
| Postcondition| On succeed, the user will see a list of his tasks with status “bidded” |
|Basic Flow| 1. User clicks “View my bidded tasks” option <br/>2. User will see a list of his tasks with status “bidded” <br/>|
|Alternative Flow| User can choose how to sort those tasks (By name, date, price…) |
|Exception Flow| If the user does not have any bidded tasks, the user will see a window with “You currently do not have any bidded tasks”. |

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="05.05.01">**05.05.01**</a>  |
| Name | View Bids On One Task |
| Participating Actors| Task Requester |
|Goal |User can view a list of bids on one task|
|Trigger | User choose a task from bided tasks list |
| Precondition | User need to have at least one task in bidded status|
| Postcondition| If succeed, the user can see the bids on that task |
|Basic Flow| 1. User click a valid task <br/>2. User see task title, task description, task location on map, profile picture, task status and a list of bids on that task with the bidder’s username and monetary account.<br/>|
|Alternative Flow| User can choose how to sort those tasks (By name, date, price…) |
|Exception Flow| |

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="05.06.01">**05.06.01**</a>  |
| Name | Accept Bid |
| Participating Actors| Task Requester |
|Goal | User can accept a bid |
|Trigger | User clicks an “Accept” button on the US 05.05.01 bid list |
| Precondition | |
| Postcondition| If succeed, the user can accept a bid, the system will automatically send the task provider a notification, delete other bids and set the task’s status to assigned. |
|Basic Flow| 1. The user clicks “Accept” option <br/>2. System accepts bid. <br/>3. System send sends notification to task Provider <br/>4. System clears any remaining bids on taks |
|Alternative Flow| User can choose how to sort those tasks (By name, date, price…) |
|Exception Flow| |

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="05.07.01">**05.07.01**</a>  |
| Name | Decline Bid |
| Participating Actors| Task Requester |
|Goal | User can decline a bid |
|Trigger | The user can click a decline button on the bids list |
| Precondition | |
| Postcondition|1. If succeed, the user can decline a bid, the system will automatically delete the bids from the user’s bid list and send the task provider a notification. <br/> 2. If that is the only bid of the task, then the task’s status will be set to “requested” and the task will be removed from the bidded tasks list. <br/>|
|Basic Flow| The user click “Decline” option, the bid get declined. |
|Alternative Flow| The user clicks cancel, the user will go back to the bids list |
|Exception Flow| |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="6.01.01">**6.01.01**</a>  |
| Name | View my assigned task list (provider)  |
| Participating Actors| |Task Provider|
|Goal |For a task to be added while offline and synced once online |
|Trigger | User selects “View my tasks” |
| Precondition |User has account. (User does not have to have assigned tasks) |
| Postcondition|User will either see a list of his/her tasks in status “Assigned” or, will see an empty screen informing the user they have no tasks currently|
|Basic Flow|  1. System will present a scrollable list of tasks. Each item will show the amount of  my bid, the status (either “Assigned” or “Completed”), the name of the requester, and the title of the task. There is also an option to view only those in “Assigned” or “Completed”  <br/> 2. User selects “Assigned”  <br/>3. System filters list to only present tasks in status “Assigned”. The system presents a UI similar to 1, except “Assigned” is clearly selected.  <br/>4. User selects “Completed”  <br/>5. System filters list to only present tasks in status “Completed”. The system presents a UI similar to 1, except “Completed” is clearly selected.|
|Alternative Flow| *View Task*  <br/>3.1 or 5.1 User Selects an item  <br/>3.2 or 5.2 System proceeds to US [06.03.01](#6.03.01) <br/> 3.2 or 5.2 System proceeds  to US [09.02.01](#9.2.01)  |
|Exception Flow| |


| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="6.02.01">**6.02.01**</a>  |
| Name | Task Requester |
| Participating Actors|Task Requester|
|Goal |For the task status to be set to “Requested” and reopen it for bidding. |
|Trigger | User selects “Task” in view from [6.01.02](#6.01.02) (View my assigned tasks)|
| Precondition |User has account. (User does not have to have assigned tasks)|
| Postcondition|The task selected will now be set with status “Requested” and open for bidding.    |
|Basic Flow|  1.  User will select task from list of tasks in US [06.01.01](#6.01.01) <br/>2.  System will present detailed view of task, with  “Title”, “Description”, Requester user name, the bid amount, photo (if attached), address(if provided), and geo-location action item (if provided). There is an action item listed next to to “Status” <br/>3.  User will initiate action item next to Status. <br/>4.  System presents drop down with options of “Done”, “Requested” <br/>4.  User selects “Requested” <br/>5.  System will change status of Task and present details in view mode.  |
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
|Alternative Flow|*View Requester*  <br/> 2.1a. User clicks Requester user name  <br/>2.2a System proceeds to US [03.03.01](#3.03.01) <br/><br/>*View Geo-location*  <br/>2.1b. User selects geo-location action item  <br/> 2.2b. System proceeds to  US [10.02.01](#10.02.01)<br/><br/>*View Photo*  <br/>2.1c. User clicks on image  <br/>2.2c.  System proceeds  to US [09.02.01](#9.02.01)  |
|Exception Flow|  |



| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="7.01.01">**7.01.01**</a>  |
| Name | Change my task status|
| Participating Actors|Task Requester|
|Goal |For the task status to be set to “Done” |
|Trigger | User selects “Task” in view from [6.01.01](#6.01.01) (View my assigned tasks) |
| Precondition |User has account. (User does not have to have assigned tasks)|
| Postcondition|The task selected will now be set with status “Done”    |
|Basic Flow| 1.  User will select task from list of tasks in US [6.01.01](#6.01.01)  <br/> 2.  System will present detailed view of task, with  “Title”, “Description”, Requester user name, the bid amount, photo (if attached), address(if provided), and geo-location action item (if provided). There is an action item listed next to to “Status”  <br/> 3.  User will initiate action item next to Status  <br/> 4.  System presents drop down with options of “Done”, “Requested”  <br/> 4.  User selects “Done”  <br/> 5.  System will change status of Task and present details in view mode. |
|Alternative Flow|  |
|Exception Flow|  |

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="7.02.01">**7.02.01**</a>  |
| Name | Change my task status|
| Participating Actors|Task Requester|
|Goal |For the task status to be set to “Done” |
|Trigger | User selects “Task” in view from [6.01.01](#6.01.01) (View my assigned tasks) |
| Precondition |User has account. (User does not have to have assigned tasks)|
| Postcondition|The task selected will now be set with status “Done”    |
|Basic Flow| 1.  User will select task from list of tasks in US [6.01.01](#6.01.01)   <br/> 2.  System will present detailed view of task, with  “Title”, “Description”, Requester user name, the bid amount, photo (if attached), address(if provided), and geo-location action item (if provided). There is an action item listed next to to “Status”  <br/> 3.  User will initiate action item next to Status  <br/> 4.  System presents drop down with options of “Done”, “Requested”  <br/> 4.  User selects “Done”  <br/> 5.  System will change status of Task and present details in view mode. |
|Alternative Flow|  |
|Exception Flow|  |


| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="8.01.01">**8.01.01**</a>  |
| Name | Add task offline  |
| Participating Actors| |Task Requester|
|Goal |For a task to be added while offline and synced once online |
|Trigger | User follows prompt of “Edit Task” in US 01.03.011 |
| Precondition |User has account and is currently offline |
| Postcondition|While offline - A task will be created/stored locally When online - task will be synced with db and updated.|
|Basic Flow|   1. System presents user with flow from [US 01.01.01](#1.01.01)  <br/> 2. User save Task  <br/>3. System present user with message that user is currently offline, but once online the task will be published.    <br/> 4. System presents user with list view US 01.02.01. Newly added task has status of “...”  <br/> 5. User eventually connects  <br/> 5. System creates dialog for customer, letting them know they are syncing the data.  <br/>6. System presents “Success” message when all information is synced.  <br/> 7. System updates status of unpublished tasks status to “Requested” |
|Alternative Flow||
|Exception Flow| System was unable to sync data   <br/> 7.1. System present user with message saying an error occurred along with the title of the Task(s) that were unable to be added. |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="8.02.01">**8.02.01**</a>  |
| Name | Edit task offline  |
| Participating Actors| |Task Requester|
|Goal | For a task to be edited while offline and synced once online |
|Trigger | User follows prompt of “Edit Task” in US 01.03.01 |
| Precondition | User has account with tasks created and is currently offline |
| Postcondition|While offline - The edited task will be updated/stored locally When online - task will be synced with db and updated.|
|Basic Flow| 1.  System presents user with flow from US 01.03.01 but with exception<br/> 2.  User has saved changes to Task <br/> 3.  System present user with message that user is currently offline, but once online the task changed will be published <br/>4.  System presents user with list view US 01.02.01. Any changes are reflected in the list view.  <br/> 5.  User eventually connects <br/> 6.  System creates dialog for customer, letting them know they are syncing the data. <br/>7.  System presents “Success” message when all information is synced. |
|Alternative Flow||
|Exception Flow| System was unable to sync data  <br/> 7.1.  System present user with message saying an error occurred along with the title of the Task(s) that were unable to be edited.  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="9.01.01">**9.01.01**</a>  |
| Name |Adding Photographs|
| Participating Actors|Task Requester|
|Goal |Allow the task requester to attach photographs to one of their tasks|
|Trigger |1. On creation (see US 01.01.01 task creation)<br/>2. On edit (see US 02.01.01)|
| Precondition |Task requester is creating or editing a task(see 01.01.01 or 01.03.01)|
| Postcondition|System saves pictures as part of additional details|
|Basic Flow|1. User selects add photograph(s) option.<br/>2. System brings up user’s saved photographs.<br/>3. User selects photographs they want to display.<br/>4. System saves photographs as part of task.|
|Alternative Flow||
|Exception Flow|Access to photos not granted<br/>2.1 System prompts user to allow access to photographs<br/>&nbsp;&nbsp;2.1.1If user chooses not to allow, system returns user to the task creation/edit page|

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="9.02.01">**9.02.01**</a>  |
| Name | View Attached Photographs|
| Participating Actors|Task Requester or Task Provider|
|Goal |Allow the task requester or the task provider to view any attached photograph for a task.|
|Trigger | The task requester or the task provider click on the photograph attached to the task. |
| Precondition | The task requester has attached photographs to the task.|
| Postcondition| |
|Basic Flow|  1.User click the on the photograph on the detailed Task UI <br/>2.The user interface change from provider view Task/requester view Task to provider view Task Photo/requester view Task Photo which only display the task title and the photo. <br/> 3.User can click the return button which located at the top left corner to return to the previous page (provider view Task/requester view Task). |
|Alternative Flow| |
|Exception Flow|If there is no photograph for this task there will be no reaction by clicking the blank photo field since it was optional when task Requester create a task.|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="9.03.01">**9.03.01**</a>  |
| Name |Photo size|
| Participating Actors|Sys admin|
|Goal |All uploaded photographs under 65536 bytes in size|
|Trigger |A Task requester adds photograph(s) (see US 09.01.01)|
| Precondition |A task requester attempts to add photographs to a task|
| Postcondition|Only photographs of specified size or under may be added|
|Basic Flow|1. System receives photograph(s)<br/>2. If a photo is over the specified limit, do either:<br/>&nbsp;&nbsp;2.1 Save only the photos under specified size<br/>&nbsp;&nbsp;2.2 Return user to select photo page|
|Alternative Flow||
|Exception Flow||

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="10.01.01">**10.01.01**</a>  |
| Name |Adding Location|
| Participating Actors|The Task Requester|
|Goal |Allow Task Requester to specify a geo location to one of their tasks|
|Trigger |1. On creation (see US 01.01.01 task creation--- Basic flow 2)<br/> 2.On edit (see US 02.01.01 --- Basic flow 3.4)|
| Precondition |User is trying to create a new task or to edit a exist task.|
| Postcondition|System saves the location as part of additional details.|
|Basic Flow|1.User click on the blank with the hint “Address/Location(optional)” to input their location or edit an existing one.<br/>2. System recognize what the user typed or changed in the blank after user click the add/edit button.<br/>3.System save the original address or save the changes as the part of the task’s details.<br/>4.Finally after system recognize and save the information of location, it will show the detail of the location on the mini-map.|
|Alternative Flow|1. User can also click on the mini-map directly to show the information about his/her location.<br/>2.The system will still recognize and save the information as the part of the task’s details after user click the add/edit button.|
|Exception Flow|Here if the user enter an invalid location in the blank, then the interface will pop a message “Address not found ” as a reminder.|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="10.02.01">**10.02.01**</a>  |
| Name |View the location of the task|
| Participating Actors|Task requester or Task provider|
|Goal |Allow the task requester or provider to check the location of the task in a new interface.|
|Trigger |Click on the map when viewing a task.|
| Precondition |The user is currently viewing a task.|
| Postcondition||
|Basic Flow|1. User click the on the map on the view page.<br/>2. The user interface change from provider view Task/requester view Task to provider view Task Location/requester view Task Location which only display the task title, the map which shows the location graphically and a textual location address.<br/>3.User can click the return button which located at the top left corner to return to the provider view Task/requester view Task.|
|Alternative Flow|1. User can also click on the mini-map directly to show the information about his/her location.<br/>2.The system will still recognize and save the information as the part of the task’s details after user click the add/edit button.|
|Exception Flow|If there is no information of the location for this task then there will be no informations will be shown in this interface(provider view Task Location/requester view Task Location) except the title of the task since it was optional when task Requester create a task.|



| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="10.03.01">**10.03.01**</a>  |
| Name |Showing all the task nearby|
| Participating Actors|The task provider|
|Goal |To show all the task nearby the task provider within 5 km|
|Trigger |Click the location icon which located at the bottom line|
| Precondition ||
| Postcondition|Save the change if the task provider place bid to a requested task or place bid to a bided task|
|Basic Flow|1. After the task provider entered this interface, the map will show all the task within 5km by the center of user’s current location.<br/>2. User can select a task by click on it in the map and it will change the interface to the information of the task.<br/>3.Now user can place bid to an requested task or add bid to an bidded task.<br/>4.Finally user click place bid to save the change.<br/>5.Click on the top-right button to back to the Provider Task Map.<br/>6.The user can select a another task to do again from step 2 or click the top-right button to back to the previous page.|
|Alternative Flow||
|Exception Flow|Since we can click the location icon which located at the bottom line, if we try to change some information in the previous page and we didn’t save it, this may cause some problems of losing data.|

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
| ID |   <a name="11.03.01">**11.03.01**</a>  |
| Name | Edit a Review |
| Participating Actors|Task Requester|
|Goal |For the task requester to edit their initial review of a Task Provider |
|Trigger | User selects UI action item next to Task Provider user name on Details Task View of one of their Tasks that is in “Done” status.  |
| Precondition |User has account, and user has a task in “Done” status with an existing review. |
| Postcondition| User review is updated.    |
|Basic Flow|  1.  System presents user with UI screen showing “Task Provider” user name, the Rating the user previously gave, and comment (if exists). There is also an action item the user can select to edit. <br/> 2. User clicks action item to edit. <br/> 3. User can input into the Comment field and adjust rating<br/> 4. User inputs text and edits rating. <br/> 5. User selects “Save” <br/>  6. System refreshes Review UI with new text edits and rating edits. |
|Alternative Flow||
|Exception Flow| |


| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="11.04.01">**11.04.01**</a>  |
| Name | Review Notification |
| Participating Actors|Task Provider|
|Goal |For the Task Provider to be notified of a new “Review” |
|Trigger |A Task Requester updates/saves a review against the “Task Provider”|
| Precondition |Task Provider was assigned to a Task, and that Task had been set to “Done” |
| Postcondition|Task Requester is notified of Review.  |
|Basic Flow| 1. System presents user with message indicating they have been reviewed. On the notice is a link to see the review.  <br/>2. User selects Link  <br/>3. System redirects user to their “Contact Information UI”. Displayed is their photo (if any), name, and contact info. As well there is an average rating, and at the top of their rating and comment section is a new rating and comment. |
|Alternative Flow|  *Ignore Notification* <br/>2.1 User swipes notification aside. |
|Exception Flow| |

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="11.05.01">**11.05.01**</a>  |
| Name | Add Review |
| Participating Actors| Task Requester |
|Goal | User can give a rating and review to the task provider|
|Trigger | After the task is done, the user can click a button called “Rate The Provider” |
| Precondition | The task is done |
| Postcondition|1. If success, the review and rating will be posted <br/> 2. The average rating will be displayed as a number beside the user's name with the total number of reviews(For task provider is the average star that received and for task requester will be the average star that they give)<br/>|
|Basic Flow| 1. The user clicks the “Rate The Provider” button  <br/> 2. The system presents the user with UI to rate (view stars) and review (maximum: 300 char) <br/> 2. The user enters input and rating <br/> 4. The user click save  <br/> 5. The system refreshes the UI with the rating saved <br/> 6. The user can edit\delete the review within 30 min(If the user chooses to delete the review, then this time will not be counted) <br/> 7. After the first review is posted, the user will be allowed to add one more review(only allow once and no deadline) <br/> 8. The user clicks the “Add Another Review” button <br/> 9. The user can give the provider one to five stars <br/> 10. Then the user can write some review(maximum: 300 char) <br/> 11. Then user click save <br/>  12. The review and rating will be posted online <br/> 13. The user can edit\delete the review within 30 min(If user choose to delete the review, then this time will not be counted) <br/>|
|Alternative Flow| 4.1 The user saves with out a rating <br/> 4.2 The system notifies the user that that  rating must be selected to save  |
|Exception Flow| |