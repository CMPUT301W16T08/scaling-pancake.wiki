<h2>Use Cases</h2>

<p><b>US 01.01.01 AddInstrument</b><br>
<i>Participating Actors:</i> Owner<br>
<i>Goal:</i> Owner adds an instrument to their instruments<br>
<i>Trigger:</i> Owner chooses the "add" option<br>
<i>Precondition:</i> Owner has instrument, knows instrument name and description<br>
<i>Postcondition:</i> Instrument is added to owner's instruments and displayed along with their other instruments<br>
</p>


<p>
<i>Basic Flow:</i>
</p>
<ol>
<li>System displays text fields with labels "instrument type" and "description"
<li>User enters in the instrument type and a description
<li>User presses the save button
<li>System saves the instrument
<li>System displays updated list of instruments for the user
</ol>

<p><i>Exceptions:</i></p>

----------------------------------------------------------------------------------------------------------------
<p>
<b>US 01.02.01 ViewInstruments</b><br>
<i>Participating Actors:</i> Owner<br>
<i>Goal:</i> Owner views a list of their instruments<br>
<i>Trigger:</i> Owner chooses the "My instruments" tab<br>
<i>Precondition:</i> Owner has some instruments already<br>
<i>Postcondition:</i> Owner can see their instruments<br>
</p>

<p>
<i>Basic Flow:</i>
</p>
<ol>
<li>System displays the owner's instruments
</ol>

<p><i>Exceptions:</i></p>


-------------------------------------------------------------------------------------------------------------------
<p>
<b>US 01.03.01 ViewInstrument</b><br>
<i>Participating Actors:</i> Owner<br>
<i>Goal:</i> Owner views instrument and its associated information<br>
<i>Trigger:</i> Owner chooses a specific instrument from a list of their instruments<br>
<i>Precondition:</i> User is viewing their instruments<br>
<i>Postcondition:</i> Owner is viewing a specific instrument<br>
</p>

<p>
<i>Basic Flow:</i><br>
</p>
<ol>
<li>User selects a specific instrument
<li>System presents information about that instrument on a new screen
</ol>

<p><i>Exceptions:</i><br>
<i>Extends:</i><br>
ViewInstruments<br></p>

--------------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 01.04.01 EditInstrument</b><br>
<i>Goal:</i> Edit an instrument<br>
<i>Trigger:</i> User selects an instrument from the list of instruments<br>
<i>Precondition:</i> User has a list of instruments already amd wants to change the information associated with it.<br>
<i>Postcondition:</i> Instrument is edited and the new information is displayed<br>
</p>

<p><i>Basic Flow:</i><br></p>
<ol>
<li>User selects a specific instrument
<li>System displays the instrument information
<li>User selects the part they want to edit
<li>User types in the new information
<li>User selects save
<li>System saves the information
<li>System displays the updated information about the instrument
</ol>

<p><i>Exceptions:</i></p>
<p><i>Extends:</i><br>
ViewInstruments
</p>

--------------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 01.05.01 DeleteInstrument</b><br>
<i>Participating Actors:</i> User<br>
<i>Goal:</i> Remove instrument from instrument list<br>
<i>Trigger:</i> Delete button selected<br>
<i>Precondition:</i> Instrument exists in list<br>
<i>Postcondition:</i> Instrument is no longer in list<br>
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>User selects the remove button in one of the views where the instruments are displayed
<li>An 'are you sure you want to delete this instrument' message is dislayed with yes/no options
</ol>

<p><i>Exceptions:</i><br>
The instrument was not removed properly. Should not occur outside of model tests.<br>
</p>

<p><i>Test Descriptions:</i><br>
Attempt to delete an instrument from the list of instruments.<br>
-Verify that the instrument is no longer present in the list<br>
Attempt to delete an instrument that does not exist.<br>
-An exception should occur
</p>

-----------------------------------------------------------------------------------------------------------------------
<p><b>US 03.01.01 CreateUserProfile</b><br>
<i>Participating Actors:</i> User<br>
<i>Goal:</i> User creates a profile<br>
<i>Trigger:</i> New profile button selected<br>
<i>Precondition:</i> User does not exist in database already<br>
<i>Postcondition:</i> User has been added to list of users
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>User taps create profile button.
<li>A screen containing input fields for username and contact info appears.
<li>After entering this data, the user selects save.
</ol>

<p><i>Exceptions:</i><br>
The user exists already (username taken)<br>
-display an error message and wait for new input<br>
Save is clicked when the required fields are empty<br>
-prompt for input
</p>

<p><i>Test Descriptions:</i><br>
Attempt to create a new user with an existing username.<br>
-Confirm that user was not added.<br>
Attempt to create a new user with a username that is not taken.<br>
-Confirm that new user has been added.
</p>

-----------------------------------------------------------------------------------------------------------------------
<p><b>US 03.02.01 EditUserProfile</b><br>
<i>Participating Actors:</i> User<br>
<i>Goal:</i> Modify existing user data<br>
<i>Trigger:</i> Edit profile button is selected<br>
<i>Precondition:</i> Profile must exist already<br>
<i>Postcondition:</i> Profile is updated in database
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>A user taps the edit profile button
<li>Transition to a screen displaying the existing user data in editable fields
<li>The save or cancel button is selected
</ol>

<p><i>Exceptions:</i><br>
The new username is one that is taken already<br>
-display an error message and wait for new input<br>
The fields have been emptied and save is selected<br>
-prompt for input
</p>

<p><i>Test Descriptions:</i><br>
Attempt to modify an existing user and save.<br>
-Confirm that user has been modified in user list<br>
Attempt to modify an existing user and cancel.<br>
-Verify that user has no been modified in user list
</p>

-----------------------------------------------------------------------------------------------------------------------
<p><b>US 03.03.01 ViewUserProfile</b><br>
<i>Participating Actors:</i> User<br>
<i>Goal:</i> Display existing user data on screen<br>
<i>Trigger:</i> View profile button selected<br>
<i>Precondition:</i> Profile must exist<br>
<i>Postcondition:</i> Profile view is displayed on screen
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>User taps on view profile button
<li>Transition to a view of the users data fields
</ol>

<p>
<i>Exceptions:</i><br>
-Only exceptions are low-level (view visibility, button functionality, etc.)
</p>

<p><i>Test Descriptions:</i><br>
Test view intent and visibility of fields
</p>


-----------------------------------------------------------------------------------------------------------------------
<p>
<b>US 04.01.01 SearchForInstrument</b><br>
<i>Participating Actors:</i> Borrower<br>
<i>Goal:</i> Borrower can search for instruments unborrowed with a set of keywords<br>
<i>Trigger:</i> Borrower clicks on the search button<br>
<i>Precondition:</i> Borrower knows the keywords he wants to search for<br>
<i>Postcondition:</i> On success, a list of matched unborrowed instruments with their description, owner’s username, and status is shown<br>
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>System prompts to borrower to enter keywords
<li>Borrower enters and submits a set of keywords, separate by comma
<li>System lists unborrowed instruments whose description contains all the keywords with their description and owner’s contact information
</ol>

<p><i>Exception:</i><br>
If there are no mathing instruments<br>
System prompts borrower that there is no matching<br>
Borrowed clicks on OK button<br>
System returns to step 1
</p>

<p><i>Test:</i><br>
Test if the system returns the right list<br>
Test if there is no matching system return false
</p>
 
----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 05.01.01 BidOnInstrument</b><br>
<i>Participating Actors:</i> Borrower<br>
<i>Goal:</i> Borrower can bid on an instrument after searching<br>
<i>Trigger:</i> Borrower clicks on the bid button<br>
<i>Precondition:</i> Borrower has selected one instrument that is in the returning list of SearchForInstruments<br>
<i>Postcondition:</i> On success, the bid list of the instrument has the new bid in it and the instruments appears in the borrower’s current bids as borrower list
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>System prompts to ask borrower to input the monetary rate he wants to set (in dollars per hour)
<li>Borrower submits the monetary rate
<li>Borrower clicks on confirm button
</ol>

<p>
<i>Exception:</i><br>
If the instrument status changes to borrowed before confirm,<br>
system prompts to borrower that the instrument is not available<br>
Borrower clicks on OK button<br>
System returns to the result of SearchForInstruments page
</p>

<p><i>Extends:</i><br>
SearchForInstruments<br>
</p>

<p><i>Test:</i><br>
Test for successfully bid<br>
The status changed before bid
</p>
 
 
 
----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 05.02.01 ViewCurrentBidsAsBorrower</b><br>
<i>Participating Actors:</i> Borrower<br>
<i>Goal:</i> Borrower views the list of instruments he has bided on that are still pending with their description, owner username and my bid<br>
<i>Trigger:</i> Borrower choose view my bids as borrower option<br>
<i>Precondition:</i> Borrower has logged in<br>
<i>Postcondition:</i> On success, a list of instruments bided by borrower will be shown.<br>
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>Borrower click view current bid as borrower option
<li>System shows a list of bided instruments with their description, owner’s username and my bid. 
</ol>

<p><i>Exception:</i><br>
If borrower has not bided on any instrument<br>
System display empty list view<br>
</p>
 
<p><i>Test:</i><br>
Test for no bids for borrower<br>
Test to see if returns right list
</p>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 05.03.01 BidNotification</b><br>
<i>Participating Actors:</i> Owner<br>
<i>Goal:</i> Owner gets a notification when a new bid is placed on an owned instrument<br>
<i>Trigger:</i> A user places a bid on a instrument owned by the Owner<br>
<i>Precondition:</i> Owner owns the instrument that is being bid on and it's status is not "borrowed"<br>
<i>Postcondition:</i> On success, the owner gets a notification<br>
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>Owner clicks the view notifications button
<li>System displays the bid notifications
</ol>
 
----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 05.04.01 ViewCurrentBidsAsOwner</b><br>
<i>Participating Actors:</i> Owner<br>
<i>Goal:</i> Owner views the list of his instruments that has been bided on<br>
<i>Trigger:</i> Owner choose view current bids as owner option<br>
<i>Precondition:</i> Owner has logged in<br>
<i>Postcondition:</i> On success, a list of owner’s instruments that has bids will be displayed
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>Owner click view current bid as owner option
<li>System shows a list of owner’s instruments that has been bided on, with instruments’ description each bid has borrower’s username and monetary rate
</ol>

<p><i>Exception:</i><br>
If owner has no instruments that are bidded<br>
System display empty list view
</p>
 
<p><i>Test:</i><br>
Test for no bids for owner<br>
Test to see if returns right list
</p>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 05.05.01 ViewBidsOnInstrument</b><br>
<i>Participating Actors:</i> Owner<br>
<i>Goal:</i> Owner views the current bids on a instrument<br>
<i>Trigger:</i> Owner chooses the View Bids option on an instrument in his inventory.<br>
<i>Preconditions:</i> Owner is logged in.<br>
<i>Postconditions:</i> On success, the current bids on the instrument are displayed.
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>System displays the current bids.
</ol>

<p><i>Exceptions:</i><br>
There are no current bids
</p>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 05.06.01 AcceptBidOnInstrument</b><br>
<i>Participating Actors:</i> Owner<br>
<i>Goal:</i> Owner accepts a bid on an instrument<br>
<i>Trigger:</i> Owner chooses the Accept Bid option on a bid.<br>
<i>Preconditions:</i> Owner is logged in.<br>
<i>Postconditions:</i> On success, the owner accepts a bid, the status of the instrument is set to borrowed and all other bids on the instrument are declined.
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>System prompts the owner for confirmation.
<li>Owner confirms.
<li>System provides borrower with Bid Accepted! message.
<li>System displays Success! message to owner.
</ol>

<p><i>Exceptions:</i><br>
If owner does not confirm, the use case ends.
</p>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 05.07.01 DeclineBidOnInstrument</b><br>
<i>Participating Actors:</i> Owner<br>
<i>Goal:</i> Owner declines a bid on an instrument<br>
<i>Trigger:</i> Owner chooses the Decline Bid option on a bid.<br>
<i>Preconditions:</i> Owner is logged in.<br>
<i>Postconditions:</i> On success, the bid is declined.
</p>

<p><i>Basic Flow:</i>
<ol>
<li>System prompts the owner for confirmation.
<li>Owner confirms.
<li>System provides borrower with Bid Declined! message.
<li>System displays Success! message to owner.
</ol>

<p><i>Exceptions:</i><br>
If owner does not confirm, the use case ends.
</p>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 06.01.01 ListOfBorrowedItems</b><br>
<i>Participating Actors:</i> Borrower<br>
<i>Goal:</i> As a borrower, allow the user to view a list of things the user is borrowing, each thing with its description and owner username
<br>
<i>Trigger:</i> Borrower chooses view borrowed instruments option.<br>
<i>Preconditions:</i>  Borrower has logged in. <br>
<i>Postconditions:</i> on success, a list of items which is borrowed by the user are displayed.
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>Borrower chooses Borrowed option.
<li>Systems request data from server.
<li>System directs the borrower to the borrowed instruments page.
<li>Borrower select item to view in detail and owner's username.
<li>System request item data from server.
</ol>

<p><i>Exceptions:</i><br>
Borrower does not have connection to the server<br>
</p>
----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 06.02.01 ListOfOwnedItems</b><br>

<i>Primary Actor:</i> Owner<br>
<i>Goal:</i> As an owner, allow the user to view a list of my things being borrowed, each thing with its description and borrower username.<br>
<i>Trigger:</i> Owner chooses view being borrowed instruments option<br>
<i>Precondition:</i> Owner has logged in<br>
<i>Postcondition:</i> on success, a list of items which is owned by the user and being borrowed by others are displayed<br>
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>Owner chooses being borrowed option 
<li>Systems request data from server 
<li>System directs the owner to the being borrowed instruments page 
<li>Owner select item to view in detail and borrower's username 
<li>System request item data from server
</ol>

<p><i>Exceptions: </i><br>
Owner does not have connection to the server <br>
</p>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 07.01.01 MarkItemReturned</b><br>

<i>Primary Actor:</i> owner<br>
<i>Goal:</i> As an owner, it allow the user the to set a borrowed thing to be available when it is returned.<br>
<i>Trigger:</i> Owner chooses view being borrowed instruments option and then long click the item and choose yes option<br>
<i>Precondition:</i> Owner has logged in, at least one item is being borrowed<br>
<i>Postcondition:</i> on success, a list of items which is owned by the user and being borrowed by the others are displayed and is set to be available for the next borrower.
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>Owner chooses being borrowed option
<li>Systems request data from server
<li>System directs the owner to the being borrowed instruments page
<li>Owner select item and long click it to choose the yes option to set the item available
<li>System request item data from server
<li>set the borrowed by information to be none
<li>set the borrowed flag to be false
</ol>

<p><i>Exceptions:</i><br>
Owner does not have connection to the server<br>
</p>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 08.01.01 AddInstrumentOffline</b><br>

<i>Primary Actor:</i> owner<br>
<i>Goal:</i> As an owner I want to add a new instrument while offline and have it update when connection becomes available<br>
<i>Trigger:</i> Owner clicks add instrument to add a new instrument<br>
<i>Precondition:</i> Owner has logged in, has the info for the instrument entered and is offline<br>
<i>Postcondition:</i> On success, when the user regains connection the instrument is added
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>Owner clicks Add Instrument button
<li>System saves the instrument data locally
<li>System directs the user back to the menu page
<li>When internet connection is restored the instrument is added
</ol>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 09.01.01 AddPhotoToInstrument</b><br>

<i>Primary Actor:</i> owner<br>
<i>Goal:</i> As an owner I want the option to add a photo to an instrument<br>
<i>Trigger:</i> User clicks add photo to instrument<br>
<i>Precondition:</i> Owner is logged in and in the add instrument view<br>
<i>Postcondition:</i> On success, the photo is added to the instrument.
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>Owner clicks Add Photo button
<li>System displays dialog to choose between gallery and camera
<li>Owner clicks Camera button
<li>System displays the camera
<li>Owner takes a photo
<li>System adds the photo to the instrument
<li>System returns to the Add Photo View
</ol>

<p><i>Alternate Flow:</i><br>
3.1 Owner clicks Gallery button instead of Camera button<br>
3.2 System displays the Gallery<br>
3.3 Owner chooses a photo<br>
3.4 Use case restarts at 6
</p>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 09.02.01 DeletePhotoFromInstrument</b><br>

<i>Primary Actor:</i> owner<br>
<i>Goal:</i> As an owner, it want to delete a photo from an instrument<br>
<i>Trigger:</i> Owner chooses the delete photo button<br>
<i>Precondition:</i> Owner has logged in, and is in the edit instrument view<br>
<i>Postcondition:</i> On success, the photo is deleted from the instrument
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>System deletes the photo from the instrument
<li>Systems returns the user to the edit instrument view
</ol>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 09.03.01 ViewPhoto</b><br>

<i>Primary Actor:</i> User<br>
<i>Goal:</i> As an owner or borrower i want to be able to view a photo attached to an instrument<br>
<i>Trigger:</i> User clicks on the photo of an instrument<br>
<i>Precondition:</i> User has logged in and is viewing an instrument or instrument list<br>
<i>Postcondition:</i> On success the system displays the photo.
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>System displays the photo of the instrument
<li>User clicks the back button
<li>System returns the user to the instrument/instrument list view
</ol>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 09.04.01 SizeOfPhoto</b><br>

<i>Primary Actor:</i> System<br>
<i>Goal:</i> As a system admin I want the size of the photos to be less then 65536 bytes<br>
<i>Trigger:</i> The owner of an instrument attempts to add a photo to an instrument<br>
<i>Precondition:</i> Owner has logged in<br>
<i>Postcondition:</i> On success the photo is maximum 65536 bytes in size
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>System downsizes the image to be 65536 bytes in size at maximum
<li>System continues with the add photo to instrument use case
</ol>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 10.01.01 AddPickupLocation</b><br>

<i>Primary Actor:</i> owner<br>
<i>Goal:</i> As an owner, I want to specify a pick up location for an instrument I am borrowing out<br>
<i>Trigger:</i> Owner clicks the Set Pickup Location button<br>
<i>Precondition:</i> Owner has logged in, and has accepted the bid on the instrument in question<br>
<i>Postcondition:</i> On success, the location is added to the instrument
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>System displays a Google Maps map
<li>Owner chooses a pickup location
<li>System adds the location to the instrument
<li>System returns the owner to the instrument view
</ol>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 10.02.01 ViewPickupLocation</b><br>

<i>Primary Actor:</i> Borrower<br>
<i>Goal:</i> As a borrower I want to view the location to pick up an instrument I am borrowing<br>
<i>Trigger:</i> Borrower clicks the view pickup location button<br>
<i>Precondition:</i> Borrower has logged in and is borrowing the instrument in question<br>
<i>Postcondition:</i> On success, the system displays the pick up location for the instrument.
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>System displays a Google Maps map centered on the pick up location
<li>Borrower clicks the back button
<li>System returns the user to the instrument view
</ol>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 11.01.01 AddAudioSample</b><br>

<i>Primary Actor:</i> owner<br>
<i>Goal:</i> As an owner, I want to be able to add an audio sample to an owned instrument<br>
<i>Trigger:</i> Owner clicks the add audio button<br>
<i>Precondition:</i> Owner has logged in and is in the add instrument view<br>
<i>Postcondition:</i> On success, the user records an audio sample and it is added to the instrument
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>System displays the Record Audio View
<li>Owner clicks the record button
<li>System starts the microphone
<li>System records audio
<li>Owner clicks the record button
<li>System stops the microphone
<li>Owner clicks the add audio button
<li>System adds the audio sample to the instrument
<li>System returns the user to the add instrument view
</ol>

----------------------------------------------------------------------------------------------------------------------------
<p>
<b>US 11.02.01 PlayAudioSample</b><br>

<i>Primary Actor:</i> User<br>
<i>Goal:</i> As a User I want to play the audio sample for an instrument<br>
<i>Trigger:</i> User clicks the play audio button on in the instrument view<br>
<i>Precondition:</i> User is logged in and viewing an instrument<br>
<i>Postcondition:</i> On success, the audio sample is played from the speakers
</p>

<p><i>Basic Flow:</i></p>
<ol>
<li>System plays the audio sample
</ol>

<p><i>Alternate Flow:</i><br>
1.1 If no audio sample, the system displays a "No audio sample" toast to the user<br>
</p>