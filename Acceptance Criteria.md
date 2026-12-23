Us-1:Student Registration
  Given:The student is on the registration page
  When:Valid details are entered
  Then:The system should create a new student account
  
Us-2:Student Login
   Given:Student has a registered account
   When:correct credential are entered
   Then:Student should be logged in successfully
   
Us-3:View Events
    Given:Student is logged in
    When:Events page is opened
    Then:list of upcoming events should be displayed
  
Us-4:Event Registration
     Given:student is logged in
     When:student clicks on register for an event
     Then:participation should be confirmed
    
Us-5:Add Event
     Given:admin is logged in
     When:Event details are submitted
     Then:Event should be added to the system
     

     
