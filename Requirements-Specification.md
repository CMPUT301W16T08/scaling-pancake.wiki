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

<p>
<i>Essential Use Case:</i><br>
AddInstrument<br>
User intentions<br>
System Responsibility<br>
Select "add" option<br>   			 
Request instrument name and description<br>
Enter in information<br>
Select "save"<br>
Save the instrument<br>
Present the updated list of owner's instruments to the owner<br>
</p>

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

<p>
<i>Essential Use Case:</i><br>
ViewInstruments<br>
User intentions<br>   				 
System Responsibility<br>   							 
System displays the owner's instruments<br>
</p>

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


<p>
<i>Essential Use Case:</i><br>
ViewInstrument<br>
User intentions<br>
System Responsibility<br>
Select a specific intrument<br>
Display instrument information to the screen<br>
</p>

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

<p>
<i>Essential Use Case:</i><br>
EditInstrument<br>
User intentions<br>
System Responsibility<br>
User selects a specific instrument<br>
System displays the instrument information<br>
User selects the part they want to edit<br>
User types in the new information<br>
User selects save<br>
System saves the information<br>
System displays the updated information about the instrument<br>
</p>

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

<p><i>Exceptions:</i>
The user exists already (username taken)<br>
-display an error message and wait for new input<br>
Save is clicked when the required fields are empty<br>
-prompt for input
</p>

<p><i>Test Descriptions:</i>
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

<p><i>Exceptions:</i>
The new username is one that is taken already<br>
-display an error message and wait for new input<br>
The fields have been emptied and save is selected<br>
-prompt for input
</p>

<p><i>Test Descriptions:</i>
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
<i>Exceptions:</i>
-Only exceptions are low-level (view visibility, button functionality, etc.)
</p>

<p><i>Test Descriptions:</i>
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
 
<p><b>***link to test code here and remove this paragraph***</b><br>
<i>
  	//test if get right list
  	public SeachForInstrumentsTest(){
              	// SearchForInstruments should return an ArrayList of instruments
              	ArrayList<instrument> totalList;
              	ArrayList<instrument> result;
              	Instrument ins1 = new Instrument(“owner1”,“guitar,red,1999”);
              	Instrument ins2 = new Instrument(“owner2”, “guitar,red,2000”);
              	Instrument ins3 = new Instrument(“owner3”, “guitar,blue,2001”);
Instrument ins4 = new Instrument(“owner4”, “guitar,red,2002”);
Instrument ins5 = new Instrument(“owner5”, “guitar,yellow,2003”);
              	
              	totalList.add(ins1);
totalList.add(ins2);
totalList.add(ins3);
totalList.add(ins4);
totalList.add(ins5);
              	
              	result = SearchForInstruments(totalList,”guitar, red”);
              	assertEquals(result.size(),3);
              	assertTrue(result.contains(ins1));
              	assertTrue(result.contains(ins2));
              	assertTrue(result.contains(ins4));
 
              	result = SearchForInstruments(totalList,”piano”);
              	assertEquals(result.size(),0);
  	}
 </i></p>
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
<i>Exception:</i>
If the instrument status changes to borrowed before confirm,<br>
system prompts to borrower that the instrument is not available<br>
Borrower clicks on OK button<br>
System returns to the result of SearchForInstruments page
</p>

<p><i>Test:</i>
Test for successfully bid<br>
The status changed before bid
</p>
 
<p><b>***link to test code here and remove this paragraph***</b><br>
<i>
public BidOnInstrumentTest(){
  	// BidOnInstrument should return true if the bid is successful
 
  	Instrument ins1 = new Instrument(“owner1”, “guitar,1”);
  	Instrument ins2 = new Instrument(“owner2”, “guitar,2”);
Instrument ins3 = new Instrument(“owner3”, “guitar,3”);
 
  	ins1.setStatus(“available”);
  	ins2.setStatus(“bidded”);
  	ins3.setStatus(“borrowed”);
  	assertTrue(BidOnInstrument(“borrower1”,ins1, 10.5));
  	assertTrue(BidOnInstrument(“borrower1”,ins2,11));
  	assertFalse(BidOnInstrument(“borrower1”,ins3,11.5));
}
</i></p>
 
 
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

<p><i>Exception:</i>
If borrower has not bided on any instrument<br>
System display empty list view<br>
</p>
 
<p><i>Test:</i>
Test for no bids for borrower<br>
Test to see if returns right list
</p>

<p><b>***link to test code here and remove this paragraph***</b><br>
<i>
public ViewCurrentBidsAsBorrower(){
 	// ViewCurrentBidsAsBorrower should return an ArrayList of Instruments
 
        	ArrayList<Instrument> result;
  	Instrument ins1 = new Instrument(“owner1”, “guitar,1”);
  	Instrument ins2 = new Instrument(“owner2”, “guitar,2”);
  	ins1.setStatus(“bidded”);
  	ins2.setStatus(“bidded”);
 
  	result = ViewCurrentBidsAsBorrower(“borrower1”);
  	assertEquals(result.size(),0);
 
  	BidOnInstrument(“borrower1”,ins1,10);
  	BidOnInstrument(“borrower2”,ins2,10.5);
        	result = ViewCurrentBidsAsBorrower(“borrower1”);
        	assertEquals(result.size(),2);
        	assertTrue(result.contains(ins1));
        	assertTrue(result.contains(ins2));
}
</i></p>
 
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

<p><i>Exception:</i>
If owner has no instruments that are bidded<br>
System display empty list view
</p>
 
<p><i>Test:</i>
Test for no bids for owner<br>
Test to see if returns right list
</p>

<p><b>***link to test code here and remove this paragraph***</b><br>
<i>
public ViewCurrentBidsAsOwner(){
        	// ViewCurrentBidsAsOwner should return an ArrayList of Instruments
 
        	ArrayList<Instrument> result;
  	Instrument ins1 = new Instrument(“owner1”, “guitar,1”);
  	Instrument ins2 = new Instrument(“owner1”, “guitar,2”);
 
 
result = ViewCurrentBidsAsOwner(“owner1”);
  	assertEquals(result.size(),0);
 
  	ins1.setStatus(“bidded”);
  	ins2.setStatus(“bidded”);
 
  	result = ViewCurrentBidsAsOwner(“owner1”);
        	assertEquals(result.size(),2);
        	assertTrue(result.contains(ins1));
        	assertTrue(result.contains(ins2));
}
</i></p>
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

<p><i>Exceptions:</i>
There are no current bids.<br>
-System displays No Current Bids message to owner.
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

<p><i>Exceptions:</i>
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

<p><i>Exceptions:</i>
If owner does not confirm, the use case ends.
</p>