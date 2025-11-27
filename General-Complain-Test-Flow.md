## 1. General complain by resident
add-complain.yaml

`maestro test  maestro/flows/general-complain/add-complain.yaml`

  * Fill the form with following data
    * subject - Recurring Flooding at Samagi Mawatha - Blocked Drain test - (dd-MM-yyyy-hh-mm)
    * detail - 
       * Severe flooding occurs on Samagi Mawatha near the intersection of 18 Kanuwa every time there is moderate or heavy rainfall. The water pooling is consistently located around public ground. The drain appears to be blocked, as water is slow to dissipate, creating a hazard for pedestrians and making the road impassable for vehicles. This has been an issue for approximately 6 months. test - (dd-MM-yyyy-hh-mm)
  * note - 
    * Request an urgent site visit and inspection of the specific storm drain noted. The council should arrange for the drain to be hydro-jetted or mechanically cleared, and then perform a CCTV survey to identify any structural failures or underlying pipe collapses causing the frequent blockage. Proactive vegetation management (trimming roots) near the drain is also recommended to prevent recurrence. test - (dd-MM-yyyy-hh-mm)
  * assign to staff 
  * set priority to Medium

* Save it in test_fixtures table

## 2. Create and assign ticket to staff by manager
* complain-ticket-create.spec.ts
`npm run stage
npx playwright test test/general-complain/complain-to-ticket-initial.spec.ts --headed --retries=0 `

* get fixture and deserialize data field and get subject
* click complain -> click general complain
* find complain by subject from complain table

## 3. Send 1 notification
* To Staff

## 4. Update ticket by staff member
* get fixture and deserialize data field and get subject
* navigate to ticket list
* find ticket and click that
* change following fields
  * estimate - 240
  * priority - medium
  * due date - now + 14 days
  * status - In Progress

## 5. Add Comment by staff
`complain-to-ticket-initial.spec.ts`
`Add initil comment to ticket by staff`

*  search by scenario(create general complain) and get oldest one
*  deserialize data and get subject
*  go to the general complain list and select complain by subject
*  add comment button add following comment

Comment 1: Council Acknowledgment and Initial Action (Staff)
Council Staff (Highways & Drainage Team): Thank you for reporting this issue. Your complaint has been logged under reference DRN-2025-448. We acknowledge the reported hazard caused by recurring flooding near [Specific Location]. We have scheduled a preliminary inspection by a technician within the next 3 working days to confirm the blockage and assess the severity. We will prioritize cleaning this specific drain based on the inspector's report. We appreciate your patience.

## 6. Reply to the comment by resident
`reply-comment.yaml`

Comment 2: Resident Follow-up/Clarification (Resident)
Resident (Complainant): Thank you for the quick response. Can you please confirm that the inspection will also check for the source of the blockage? Simply clearing debris often works only temporarily, and the flooding returns quickly. As noted in my suggestion, if a CCTV survey is needed to check for pipe damage or root ingress, please ensure that is factored into the plan, as this has been an ongoing issue for six months. When should I expect a formal resolution timeline?

## 7. Change Status to Resolved
`change-ticket-to-resolve.spec.ts`

* get fixture and deserialize data field and get subject
* navigate to board
* select the working item
* drag to the resolved

## 8. Notification is sent to the Manager

## 9. Manager should see the ticket and close or reopen
`close-ticket.spec.ts`

* get fixture and deserialize data field and get subject
* navigate to Ticket -> Resolved
* select the working item 
* click resolved

## 10. Two Notification are sent
Staff member


