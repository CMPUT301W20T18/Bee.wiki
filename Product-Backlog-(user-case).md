|   **User Case1**	|   **Create/Sign in Profile**	|   
|:-:	|---	|
|  **Roles**	|  User (primary) 	| 
|   **Goals**	|   User creates/signs in a unique profile, their profile may be divide into driver and rider	|  
|   **Triggers**	|   User input unique username and password to create/sign in the profile	| 
|   **Precondition**	|   User knows its username and password	|  
|  **Post condition** 	|   User goes into the 	profile interface| 
|   **Flow:**		|   	| 
|   **1.**		|   User inputs its username 	| 
|   **2.**		|   User inputs its password	| 
|   **3.**		|   user click sign in button| 
|   **4.**		|   if user do not have a profile, System will first to let them input contact information then let then choose between driver and rider | 
|   **5.**		|  user input contact information | 
|   **6.**		|  user click driver/rider button | 
|   **7.**		| system save the profile and goes to profile interface | 
|   **8.**		|  if user  have a profile, app will just jump to their profile interface | 
|   **Exceptions**		|   	| 


|   **User Case2**	|   **Edit Profile**	|   
|:-:	|---	|
|  **Roles**	|  User (primary) 	| 
|   **Goals**	|   User edit profile and save profile information	|  
|   **Triggers**	|   User click the edit button to edit its contact information	| 
|   **Precondition**	|   User knows its new contact information	|  
|  **Post condition** 	|   User saves the contact information| 
|   **Flow:**		|   	| 
|   **1.**		|   User click edit button 	| 
|   **2.**		|   System goes to the edit page 	| 
|   **3.**		|   User inputs their new contact information	| 
|   **4.**		|   user click confirm button| 
|   **5.**		|   System saves the new contact information and put it into the profile 	| 
|   **Exceptions**		|   	| 

|   **User Case3**	|   **Search Profile**	|   
|:-:	|---	|
|  **Roles**	|  User (primary) 	| 
|   **Goals**	|   User search profile	and find corresponding profile|  
|   **Triggers**	|   User click the search text boxes to search contact information	| 
|   **Precondition**	|   User knows the username they wants to search	|  
|  **Post condition** 	|   User find the contact information about the username they search| 
|   **Flow:**		|   	| 
|   **1.**		|   User click search text box 	|  
|   **3.**		|   User inputs another user's username	| 
|   **4.**		|   user click the relevant item on the result list | 
|   **5.**		|   System jumps to the profile of the user's searching result 	| 
|   **Exceptions**		|   	| 

|   **User Case4**	|   **Post Request**	|   
|:-:	|---	|
|  **Roles**	|  Rider (primary) 	| 
|   **Goals**	|   Rider post a request between two locations	|  
|   **Triggers**	|   Rider click the request button to set the request, after input the starting point and destination, rider click confirm to generate a request	| 
|   **Precondition**	|   Rider wants to post a request	|  
|  **Post condition** 	|   Rider successfully post a request which is successfully saved into request list and can be searched by driver| 
|   **Flow:**		|   	| 
|   **1.**		|   User click request button 	|  
|   **3.**		|   User inputs starting point and destination	| 
|   **4.**		|   user click cancel button to cancel the request | 
|   **5.**		|   System jumps to the profile of the user's searching result 	| 
|   **Exceptions**		|   	| 


