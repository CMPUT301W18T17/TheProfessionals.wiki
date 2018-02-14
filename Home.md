Welcome to the TheProfessionals wiki!

Our app is used to connect those who require help with those who can provide the help. 
Below are some important terms used to differentiate our users and actions:

**User**
***
: Any user who is logged into our system. They can be in either of the two states listed below:  
**Requester**:  A state in which the user can create and manage their tasks, monitor who has bid on their tasks, and eventually select the person who will fufill the task (the Provider)  
**Provider**: A state in which the user can bid on created tasks, and manage any ongoing bids.   
A user must be in either the Provider or Requester view. Views are clearly distinguished by colour theme, and a user can easily switch view with a UI toggle. 

**Provider View**: The UI options and actions available to a user in the Task Provider state  
**Requester View**: The UI options and actions available to a user in the Task Requester state  



**Requester Task View**: The detailed UI and fields that show to the Task requester  
**Requester Bid View**: The list view of bids a task requester has placed bids on  
**Requester Assigned View**: The list view of tasks a task requester has been assigned  
**Add Task** The action item (button click) to create at task. Only available in the Requester View.

**Provider Task View**: The detailed UI and fields that show to the Task provider  
**Place Bid:** The action item (button click) to place a bid on a task. Only available in the Provider View.


#### Task: 
The object shared between Requesters and Providers. There is one task, but all of its attributes will not be shown between the Requester and Provider. A task will hold the following items:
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
1._Accepted bid_ (required with status "Assigned") - Requester selects from Bids. 

#### Bid: 
A bid is placed by the provider on  task and managed by the requester. A provider may only have one active bid on a task at any given time. A bid holds the following:
1. _Provider name_ -a utomatically created when a provider  places a bid)
1. _Bid Amount_ - input from provider)
1. _Bid Status_ -  action only a available to the requester which allows the requester to decline or accept a bid  
    1. _Declined bid_ - means the bid will be removed from the task  
    1. _Accepted bid_ - mean a bid is accepted, at which point all other bids will be removed from the tasks. 

#### Bid Status
A bid can be one of four states and will typically follow a transition of 'Requested'->'Bidded'->'Assigned'->'Done'. Details follow:  
1. _Requested_ - occurs when a task is open for bidding, but no one has bid on it. State change happens automatically when task is created, or, if a task is reopened to bidding by the Requester after being in an assigned state.   
1. _Bidded_ - state if at least one bid is placed on task. State change happens automatically on first bid, or, if bids are removed by provider.   
1. _Assigned_  - state when task has been assigned to one Provider. State change initiated by action of Requester.  
1. _Done_ - state when task has been listed as completed by Requester.  State change initiated by action of Requester.  


