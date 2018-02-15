* [Use Case 01.01.01] # TO ADD  
* [Use Case 01.02.01] # TO ADD  
* [Use Case 01.03.01] # TO ADD
* [Use Case 01.04.01] # TO ADD  
* [Use Case 02.01.01] # TO ADD  
* [Use Case 02.02.01] # TO ADD    
* [Use Case 3.01.01](#6.01.01) Create a Profile
* [Use Case 3.02.01](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/US%2003.02.01.md) Edit Profile
* [Use Case 3.03.01](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/US%2003.03.01.md) Retrieve Contact Info  
* [Use Case 4.01.01 & 4.02.01 (combined)](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/US%2004.01.01%20%26%20US%2004.02.01.md) Search  
* [Use Case 05.01.01] # TO ADD  
* [Use Case 05.02.01] # TO ADD  
* [Use Case 05.03.01] # TO ADD
* [Use Case 05.04.01] # TO ADD 
* [Use Case 05.05.01] # TO ADD  
* [Use Case 05.06.01] # TO ADD
* [Use Case 05.07.01] # TO ADD 
* [Use Case 6.01.01](#6.01.01) View my assigned task list (provider)
* [Use Case 6.02.01](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/US%2006.02.01.md) View my assigned Task List (requester)  
* [Use Case 6.03.01](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/US%2006.03.01.md) View Task Details  
* [Use Case 7.01.01](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/US%2007.01.01.md) Change my task status (Done)  
* [Use Case 7.02.01](https://github.com/CMPUT301W18T17/TheProfessionals/blob/master/Docs/US%2007.02.01.md)  Change my task status (Requested)  
* [Use Case 8.01.01](#8.01.01)  Add task offline  
* [Use Case 8.02.01](#8.02.01)  Edit task offline  
* [Use Case 09.01.01] # TO ADD  
* [Use Case 09.02.01] # TO ADD  
* [Use Case 09.03.01] # TO ADD 
* [Use Case 10.01.01] # TO ADD  
* [Use Case 10.02.01] # TO ADD  
* [Use Case 10.03.01] # TO ADD

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="03.01.01">**03.01.01**</a>  |
| Name |Create a Profile  |
| Participating Actors|Users|
|Goal |Profile created for the user with contact information (email and phone)|
|Trigger | Clicked on "Sign Up” button|
| Precondition |User has a name, an username and contact information (email and phone) |
| Postcondition|An account is made for user with an unique user name and contact information in place.|
|Basic Flow|  1. System provides space for the user to fill in - real name, user name, email, mailing address and phone) <br/>2. User fills in real name, user name, email and phone. <br/>3. User selects the button "Sign Up”<br/>4. System notifies the user that account/profile is created, and, directs user to the main menu with the user already logged in into this specific account. |
|Alternative Flow|*User cancels* <br/> 1. System provides space for the user to fill in - real name, user name, email, mailing address and phone. <br/>1.1. User press “Cancel” button <br/>1.2. System brings user back to main login page|
|Exception Flow| *Invalid Input exception:*  <br/> 3. User selects the button “Sign Up” <br/>3.1. System highlights any essential field that is left blank or in wrong format <br/>3.2. User fills out info and goes back to step 3 <br/>*Unique username exception:* <br/>3. User selects the button “Sign Up” <br/>3.1. System highlights username field and informs user that the username chosen is not available<br/>3.2. User picks a username and goes back to step 3 |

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
|Alternative Flow| *View Task*  <br/>3.1 or 5.1 User Selects an item  <br/>3.2 or 5.2 System proceeds to US 06.03.01 <br/> 3.2 or 5.2 System proceeds  to US 09.02.01  |
|Exception Flow| |


| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="8.01.01">**8.01.01**</a>  |
| Name | Add task offline  |
| Participating Actors| |Task Requester|
|Goal |For a task to be added while offline and synced once online |
|Trigger | User follows prompt of “Edit Task” in US 01.03.011 |
| Precondition |User has account and is currently offline |
| Postcondition|While offline - A task will be created/stored locally When online - task will be synced with db and updated.|
|Basic Flow|   1. System presents user with flow from US 01.01.01  <br/> 2. User save Task  <br/>3. System present user with message that user is currently offline, but once online the task will be published.    <br/> 4. System presents user with list view US 01.02.01. Newly added task has status of “...”  <br/> 5. User eventually connects  <br/> 5. System creates dialog for customer, letting them know they are syncing the data.  <br/>6. System presents “Success” message when all information is synced.  <br/> 7. System updates status of unpublished tasks status to “Requested” |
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
