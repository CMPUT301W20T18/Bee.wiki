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
|   **2.**		|   User inputs another user's username	| 
|   **3.**		|   user click the relevant item on the result list | 
|   **4.**		|   System jumps to the profile of the user's searching result 	| 
|   **Exceptions**		|   	| 

|   **User Case4**	|   **Post Request**	|   
|:-:	|---	|
|  **Roles**	|  Rider (primary) 	| 
|   **Goals**	|   Rider post a request between two locations	|  
|   **Triggers**	|   Rider click the request button to set the request, after input the starting point and destination, rider click confirm to generate a request	| 
|   **Precondition**	|   Rider wants to post a request and know where they is and where they wants to go	|  
|  **Post condition** 	|   Rider successfully post a request which is successfully saved into request list and can be searched by driver| 
|   **Flow:**		|   	| 
|   **1.**		|   Rider click request button 	|
|   **2.**		|   System generates an interface consists of a map, nearest driver and suggested payment 	|
|   **3.**		|  Rider can see driver's profile with contact information and ratings by clicking driver's profile photo 	|
|   **4.**		|   Rider inputs starting point and destination	| 
|   **5.**		|   if Rider wants to cancel request now, they can click cancel button to cancel the request | 
|   **6.**		|   Rider clicks cancel button 	| 
|   **7.**		|   System jump back to the profile interface 	| 
|   **8.**		|   if Rider confirm the request, Rider clicks confirm button 	| 
|   **9.**		|   System generate an floating window that rider can edit the suggested payment| 
|   **10.**		|   Rider change/unchange the payment | 
|   **11.**		|   if Rider want to cancel payment now, Rider click cancel button| 
|   **12.**		|   System back to the profile page| 
|   **13.**		|   if Rider confirm the payment, Rider click OK button| 
|   **14.**		|   System go to the request list by adding the request to the request list, indicate status waiting| 
|   **15.**		|   if Rider want to cancel the the request after send the request, Rider click the request in the request list| 
|   **16.**		|   At request interface, Rider clicks cancelled| 
|   **17.**		|   if the request has not accepted by driver, system will stop sending the message to the nearby driver and mark the status "cancelled"| 
|   **18.**		|   if the request has  accepted by driver, system will send the message to the coupling driver and mark the status "cancelled"| 
|   **19.**		|   After the ride is finished, the QR-bucks will automatically pop-out| 
|   **20.**		|   After scanned by the driver, the System will go to the page that acknowledge the rider that the payment has been paid | 
|   **21.**		|  Rider click ok button| 
|   **22.**		|   System go to the rating page to let rider rate the driver 	| 
|   **23.**		|   Rider click thumbs up\down 	| 
|   **24.**		|   System go back to the profile page to start a new request 	| 
|   **Exceptions**		|   	| 

|   **User Case5**	|   **Accept Request**	|   
|:-:	|---	|
|  **Roles**	|  Driver (primary) 	| 
|   **Goals**	|   Driver accepts the request post by the rider|  
|   **Triggers**	|   Driver accept the request, get the corresponding rider and finish the request	| 
|   **Precondition**	|   Driver know how to drive a car and has the basic sense of direction	|  
|  **Post condition** 	|   Driver send the rider to the destination| 
|   **Flow:**		|   	| 
|   **1.**		|   Driver click the search button to accept the request 	|  
|   **3.**		|   System will go to the interface of searching which consists a map the riders who sends the active request is indicate on the map and nearest rider	| 
|   **4.**		|   Driver click the indicator on the map to see the profile of the rider and the suggest payment | 
|   **5.**		|   if Driver wants to cancel, they can click cancel button 	| 
|   **6.**		|   System will go back to the profile page 	| 
|   **7.**		|   if Driver wants to accept request, they can click accept button 	| 
|   **8.**		|   System will go to the page which consists of  map profile of the rider and suggested payments, the map will show the position and the destination of the rider	| 
|   **9.**		|  After the trip is finished, the driver click the finished button 	| 
|   **10.**		|   The system active the QR-Buck scanner function to scan the QR-Bucks to accept the payment 	| 
|   **11.**		|   After scanning, system will acknowledge driver they have accepted the payment 	| 
|   **12.**		|   Driver click ok Button	|
|   **11.**		|   System go back to the profile page to accept a new request 	| 
|   **Exceptions**		|   	| 


