Registration   
>Register Resident through Mobile   
>check Resident table

Create General complain   
>log as resident to mobile app   
>Create General Complain with Video, Photo and voice in Mobile

log to Council portal as manager (Kumara )
>go to the general complain  
>create a ticket and assign to staff with required information   
>notification is sent to Staff with ticket is created

log as staff (lankika)  
>go to the board, above ticket can be seen in the first 	column(Open)  
>add Comment  
>drag and drop to second column(In Progress)  
>notification is sent to resident with ticket is created  
>add note and drag and drop to third column(Resolved)  
>notification is sent to manager with ticket is resolved


log as manager(Kumara)  
>go to the resolve ticket
>you can see resolved ticket
>you can check the ticket and if you happy close it

>rating notification is sent to the resident

Sign in as resident in mobile app
>residents mobile notification can be seen
>go to the notification and rate the service

Create Project  
> log as manager (kumara)  
> go to project page
> Create project using information

assign coordinators
>go to the project edit page
>go to the coordinator tab
>add coordinator (2)
1. Coordinator (Lankika)
2. Supporter (Nuwan)

Add Tenders
>add 2 tenders to Maga and Access construction

award tender
>selected low bid tender (Maga)

sign in as contractor (lakmal) Maga
>submit progress bar 
>select the projet and click mange progress
>Add progress

sign in as coordinator (lankika)
>select the project
>all progress report can be seen
>update approvals

Resident Mobile application view

	Projects -> Road/4 
	project list can be seen
	click project want to see
	4 Tabs (Project details, Progress, Feedback, Complains)

Add Complain
	Click complains tab and add complain button click
	add complain

sign in as manager (Kumara) to web portal
	assign to complain to staff memeber

sign in as staff (Lankika)
	go to the board or ticket then drag or change the status
	chage state onprogress -> resolve

sign in as Manager(Kumara)
	resolve ticket

TAX Management

login as manager (kumara)
add landparcel
add taxable units inside landparcel

add assesments for taxable units for 2024/2025

add one payment for 2024 at after 1 week Q4

run tax background job 8 times for 2024/2025

resident sign in to the mobile app
resident need to see 2025 arrear
q1-q4 basket and checkout the arrear


Propert Tax

Sign in as manager
go to the land registry menu
create land parcel
  Parcel Id
  Owner name
  Address
check in the parcel table

create taxable unit
  click landparcel 
  select add unit in context menu
    Unit Id
    Unit type
    Floor area
    Unit Address

check the taxable unit table

add Assessment table record for taxable unit

Script

``
INSERT INTO "Assessments" (
    "TaxableUnitID", 
    "TaxYear", 
    "AnnualValue", 
    "TaxRate", 
    "AnnualTaxAmount", 
    "AssessmentDate"
) 
VALUES (
    9,            -- TaxableUnitID (Integer/UUID)
    2024,           -- TaxYear (Integer)
    5000000.00,       -- AnnualValue (Numeric/Decimal)
    5,           -- TaxRate (Numeric/Decimal)
    25000.00,        -- AnnualTaxAmount (Numeric/Decimal)
    '2024-01-02 06:56:17.444583'    -- AssessmentDate (Date)
);
``

then backgroun job should run quarterly

We can simulate it using SCRIPT










