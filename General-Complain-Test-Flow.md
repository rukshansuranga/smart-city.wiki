1. General complain by resident
general-complains-with-fixures.yaml
* Fill the form with following data
  * subject - Recurring Flooding at Samagi Mawatha - Blocked Drain test - (dd-MM-yyyy-hh-mm)
  * detail - 
     * Severe flooding occurs on Samagi Mawatha near the intersection of 18 Kanuwa every time there is moderate or heavy rainfall. The water pooling is consistently located around public ground. The drain appears to be blocked, as water is slow to dissipate, creating a hazard for pedestrians and making the road impassable for vehicles. This has been an issue for approximately 6 months. test - (dd-MM-yyyy-hh-mm)
  * note - 
    * Request an urgent site visit and inspection of the specific storm drain noted. The council should arrange for the drain to be hydro-jetted or mechanically cleared, and then perform a CCTV survey to identify any structural failures or underlying pipe collapses causing the frequent blockage. Proactive vegetation management (trimming roots) near the drain is also recommended to prevent recurrence. test - (dd-MM-yyyy-hh-mm)
  * assign to staff 
  * set priority to Medium

* Save it in test_fixtures table

2. Create and assign ticket to staff by manager
* complain-ticket-create.spec.ts
* get fixture and deserialize data field and get subject
* click complain -> click general complain
* find complain by subject from complain table

3 Send 1 notification
* To Staff

4. Update ticket by staff member
* get fixture and deserialize data field and get subject
* navigate to ticket list
* find ticket and click that
* change following fields
  * estimate - 240
  * priority - medium
  * due date - now + 14 days
  * status - In Progress

2. Add Comment by resident
*  search by scenario(create general complain) and get oldest one
*  deserialize data and get subject
*  go to the general complain list and select complain by subject
*  add comment button add following comment

Comment 1: Council Acknowledgment and Initial Action (Staff)
Council Staff (Highways & Drainage Team): Thank you for reporting this issue. Your complaint has been logged under reference DRN-2025-448. We acknowledge the reported hazard caused by recurring flooding near [Specific Location]. We have scheduled a preliminary inspection by a technician within the next 3 working days to confirm the blockage and assess the severity. We will prioritize cleaning this specific drain based on the inspector's report. We appreciate your patience.

Comment 2: Resident Follow-up/Clarification (Resident)
Resident (Complainant): Thank you for the quick response. Can you please confirm that the inspection will also check for the source of the blockage? Simply clearing debris often works only temporarily, and the flooding returns quickly. As noted in my suggestion, if a CCTV survey is needed to check for pipe damage or root ingress, please ensure that is factored into the plan, as this has been an ongoing issue for six months. When should I expect a formal resolution timeline?

Comment 3: Council Update and Planned Work (Staff)
Council Staff (Highways & Drainage Team): The inspection was completed today, [Date]. The technician confirmed significant debris and suspected root ingress contributing to the poor flow. We have now escalated this from a simple clearance to a full jetting and maintenance job. Work is scheduled to commence on [Date, e.g., next Monday, 25/11]. We have provisionally booked the CCTV unit for the following day, subject to successful clearing, to ensure the structural integrity of the pipe is verified as per your request. We will provide a further update once the job is marked as complete.

Comment 4: Resident Confirmation and Request for Ongoing Monitoring (Resident)
Resident (Complainant): That sounds like a much more thorough plan, thank you. Please ensure that post-CCTV, the team reviews if preventative maintenance (such as regular checks or trimming) needs to be added to the schedule for this drain, given its history of problems. I will monitor the area during the next heavy rainfall and will report back if the issue persists after the works are finished.
