
project-management-flow

1. create-project by manager
   log as staff (kmumara, 123)
   click new project link in projects sidebar

   form data
     project name - Main Street Library Revitalization and Accessibility Upgrade
     description - The Main Street Library, built in 1975, requires a comprehensive renovation to meet modern community needs, improve energy efficiency, and ensure full compliance with current accessibility standards (e.g., ADA/DDA equivalents). The renovation will focus on optimizing interior space, integrating new technology, and creating flexible, multi-purpose community spaces.

   type - Building
   city - Weliveriya
   status - New
   estimated cost - 500000
   
   select location
      click map
      select search for place text field and add city (Weliveriya), it will populate latitude and longitude

   address - 28 Main street
   location note - this is near to the Peoples Bank
   start date - today - 3 months
   end date - today + 1 month 
   tender opening date - today - 3 months + 2 days
   tender closing date - today - 2 months
   
2. add fixture to test_fixture

3. assign coordinators
     get the fixture data
     sign as manager (kumara, 123)
     click list link under project
     get the project name from fixture and select it from  project table and click edit button
     click coordinators tab
       click add coordinator button
         select staff (nuwan, 123)
         select coordinator as type
         assign date - today - 3 months
         
4. add bids by manager
     get the fixture data
     sign as manager (nuwan, 123)
     click list link under project
     get the project name from fixture and select it from  project table and click edit button
     click Tender tab
       click Create New Tender and it popup form
         tender name - library project with Access construction
         submitted date - today - 3 months + 1 week
         contractor - Access Constructor
         bid amount - 600000
         click Create Tender button

         add another tender
         tender name - library project with Maga
         submitted date - today - 3 months + 1 week
         contractor - Access Constructor
         bid amount - 600000
         click Create Tender button

5. after bid dates assign project to selected bidder and assign coordinator
     get the fixture data
     sign as manager (kumara, 123)
     click list link under project
     get the project name from fixture and select it from  project table and click edit button
     click Tender project details
     wait to load select Tender to Award
     select Maga
     click update

6. add progress report from contractor
      sign as contractor (lakmal, 123)
      click project progress from side bar
      click project progress tab
      click add progress report
  
7. notification send to the project coordinator    
  
8. reviewed the progress report
     get the fixture data
     sign as manager (nuwan, 123)
     click list link under project
     get the project name from fixture and select it from  project table and click edit button
     click Tender project details
     click update approval and its open update project progress approval
     select approved from approval status dropdown
     add approved note - it is successfully finished
     click update button
     
8. review the report by coordinator 
