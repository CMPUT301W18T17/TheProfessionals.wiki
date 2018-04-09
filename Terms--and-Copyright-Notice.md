Our app is used to connect those who require help with those who can provide the help. While creating our UI and interactions we studied popular apps such as Uber, Freelancer, and Facebook for understanding how to handle screen constraints and user interactions. 

Key terms and generalized rules are listed below:   

#### Task 
This is the job required by the [requester](#r1) and fulfilled by the [provider](#p1). There is one task, but not all of its attributes will be shown between the Requester and Provider. A task will hold the following items:
1. _Requester_ - name of requester available to both requester and provider. Created automatically when requester creates task. 
1. _Title_  - available to both requester and provider. Requester inputs. 
1. _Description_ - available to both requester and provider.  Requester inputs. 
1. _Status_ - available to both requester and provider. Managed either by system or requester. 
1. _Address_ (optional) - available to both requester and provider.  Requester inputs. 
1. _Geo Location_ (optional) - available to both requester and provider.  Requester inputs. 
1. _Photo_ (optional) - available to both requester and provider.  Requester inputs. 
1. _Date_ (optional) - available to both requester and provider.  Requester inputs. 
1. _Provider_ (required with status "Assigned" +) - name of provider fufilling the task. Systems creates with action of Provider bidding. 
1. _Bids_ (required with status "Bidded") - System creates with each bid on action of Provider.   
1. _Accepted bid_ (required with status "Assigned") - Requester selects from Bids. 


A provider can only see a task that is in: 
   * Status: Requested  
   * Status: Bidded  
   * Status: Assigned and assigned to that provider  
   * Status: Done and assigned to that provider . 


A requester may only:  
   * Edit/Delete their task if it is in Status: Requested . 

#### Bid 
A bid is placed by the provider on  task and managed by the requester. A provider may only have one active bid on a task at any given time. A bid holds the following:
1. _Provider name_ - automatically created when a provider places a bid. 
1. _Bid Amount_ - input from provider. 
1. _Bid Status_ -  action only a available to the requester which allows the requester to decline or accept a bid  
    1. _Declined bid_ - means the bid will be removed from the task  
    1. _Accepted bid_ - mean a bid is accepted, at which point all other bids will be removed from the tasks. 

#### Bid Status
A bid can be one of four states and will typically follow a transition of 'Requested'->'Bidded'->'Assigned'->'Done'. Details follow:  
1. _Requested_ - occurs when a task is open for bidding, but no one has bid on it. State change happens automatically when task is created, or, if a task is reopened to bidding by the Requester after being in an assigned state.   
1. _Bidded_ - state if at least one bid is placed on task. State change happens automatically on first bid, or, if bids are removed by provider.   
1. _Assigned_  - state when task has been assigned to one Provider. State change initiated by action of Requester.  
1. _Done_ - state when task has been listed as completed by Requester.  State change initiated by action of Requester.  


#### User
A user is any user who is logged into our system. They can be in either of the two states:  
* <a name="r1">**Requester**</a> -  A state in which the user can create and manage their tasks, monitor who has bid on their tasks, and eventually select the person who will fufill the task (the Provider)  
*  <a name="p1">**Provider**</a> -  A state in which the user can bid on created tasks, and manage any ongoing bids. 
  
A user must be in either the Provider or Requester view. Views are clearly distinguished by colour theme, and a user can easily switch view with a UI toggle. Below are the key interactions and UI components (note* not complete) of the Task Provider and Requester. 


* **Provider View**: The UI options and actions available to a user in the Task Provider state  
    * UI VIEWS
       * **Provider Task View**: The detailed UI and fields that show to the Task provider  
       * **Provider Assigned Task List View**: A list of tasks view that have been assigned to a task provider
       * **Provider Search List View**: A list of tasks view determined by a search
       * **Provider Map View"**: A map view where the provider can see requested tasks within 5km of his/her location
       * **Provider Profile View**: A view that shows the Requester information for the provider
        * **User Profile View:** The view which displays the user contact info
    * ACTIONS
       * **Place Bid:** The action item (button click) to place a bid on a task from the "Provider TaskList view". Only available in the Provider View.
       * **View User:** Action item to view profile of Task Requester
       * **Edit Profile:** Action item to edit user profile






* **Requester View**: The UI options and actions available to a user in the Task Requester state  
    * UI VIEWS
        * **Requester Task View** - The detailed UI and fields that show to the Task requester
            * _Requester Task Requested view_ - detailed UI and fields when task is in 'Requested State'
            * _Requester Task Bidded view_ - detailed UI and fields when task is in 'Bidded State' 
            * _Requester Task Assigned view_ - detailed UI and fields when task is in 'Assigned State'
            * _Requester Task Done view_ - detailed UI and fields when task is in 'Done State'
        * **Requester BidList View** -  The list view of bids a task requester has with status "Bidded"
        * **Requester AssignedList View** -  The list view of tasks a task requester has with status "Assigned"
        * **Requester TaskList View** -  The list view of tasks a task requester has with Status "Assigned" or "Bidded"
        * **Requester Profile View**: A view that shows the Profile information of the Provider, including the rating. 
        * **User Profile View:** The view which displays the user contact info
    * ACTIONS
        * **Add Task** The action item (button click) in lower menu to create a task. Only available in the Requester View.
        * **View Requested Tasks** The action item (button click) in lower menu to view tasklist. Only available in the Requester View.  
        * **Edit Task** The action item (button click) on each task in "Requested Tasklist View" or "Requester AssignedList View". Only available in the Requester View.
        * **Delete Task** The action item (button click) on each task in "Requested Tasklist View". Only available in the Requester View.
        * **Decline Bid** The action item (button click) on each bid in "Requester Task View". Only available in the Requester View.
        * **Accept Bid** The action item (button click) on each bid in "Requester Task View". Only available in the Requester View.
        * **Set Done** The action item (button click) on task "Requester Task View" when Task Status is Assigned. Only available in the Requester View.
        * **Set Requested** The action item (button click) on task "Requester Task View" when Task Status is Assigned. Only available in the Requester View.
        * **Select Task Map** - Action item (button click) on "Requester Task View" which allows the user to set/edit a geo-location for the task. 
        * **Review Provider** - Action item (button click) on "Requester Task View" when task is Set to "Done". This allows the user to review the provider
       * **View User:** Action item to view profile of Task Provider
       * **Edit Profile:** Action item to edit user profile

#### Map  
This allows a task to be represented with a marker on the map. It has three different types of access:  
* **Available Tasks Map** - This is all the tasks in status "Requested" or "Bidded" within 5km of the task provider.    
* **Select Task Map** - Available to the task requester, in which they can select or edit the location of the task.  
* **Task View Map** - Allows task requester or provider to view the location of the task.      

#### Wow Factor
To help build trust between our task providers and requesters, we feature the following functionalities
* **Profile photos** - This allows a user to upload a photo what will be displayed next to their contact info.  
* **Rating and Reviews** - This allows the task requester to review a task providers after a task status has been set to "Done"  <br />
* We also added the functionality for providers and requesters to see their completed tasks. 
* We added a splash screen to help create a better user experience
* We added logout functionality, and the ability for the users to not need to sign in every time. 
* We added a date parameter to the task, for when the requester needs a task completed by a certain date


<br /> <br /> <br /> 

#### Copyright (C) 2018 Zhipeng Zhang, Kaixiang Zhang, Logan Yue, Hailan Xu, Lauren Hubert-Leblanc, Allison Boukall

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.




