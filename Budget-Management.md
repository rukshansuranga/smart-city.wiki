Budget is composed by following components

FiscalYear  
BudgetCategories  
BudgetProposals  
  Proposal votes

BudgetItems

------------------------

Schema

CouncilFiscalYears
*   CouncilFiscalYearId
*   Council
*   YearLabel
*   StartDate
*   EndDate
*   ProposalSubmissionDeadline
*   Status - Draft, Review, Active, Closed
*   TotalBudgetAmount
*   META

BudgetCategory
*   CategoryId
*   FiscalYearId
*   Name
*   Description
*   TotalAllocaton
*   Code
*   META

BudgetCategoryMapping
*   CategoryMappingId
*   SourceCategoryId
*   TargetCategoryId
*   MappingType
*   Note
*   META

BudgetProposals
*   ProposalId
*   ResidentId
*   StaffId
*   CouncilId
*   CategoryId
*   Title
*   Description
*   EstimatedCost
*   Status - Pending, UnderReview, Approved, Rejected, Review, Funded, Completed
*   IsPrivate
*   META

BudgetProposalStatusLogs
*   ProposalStatusLogId
*   ProposalId
*   Status
*   Notes
*   META

BudgetProposalVotes
*   ProposalVoteId
*   ProposalId
*   ResidentId
*   CouncilId
*   VoteType - 1: Support/Upvote, 0: Neutral, -1: Oppose/Downvote
*   Comment
*   VotedAt

 BudgetItems
*   BudgetItemId
*   CategoryId
*   ProposalId
*   Title
*   Description
*   PlannedAmount
*   ActualSpent
*   Status - Planned, InProgress, Completed, Cancelled
*   StartDate
*   EndDate
*   ResponsibleDepartment
*   META

---------------

Declare New Budget

first we need to define fiscal year and  rollover the categories

<img width="1582" height="463" alt="image" src="https://github.com/user-attachments/assets/9e0055bf-013b-4d3f-9ede-160a4a4f997c" />

<img width="873" height="1194" alt="image" src="https://github.com/user-attachments/assets/c8c8d2a1-f2a7-4c54-b701-4a4a61acd3a5" />

Manage Draft Categories

<img width="1575" height="1148" alt="image" src="https://github.com/user-attachments/assets/875b640b-d515-4d91-be63-5216964219c8" />

After that Residents and Staff submit the proposals

Create praposal

<img width="843" height="881" alt="image" src="https://github.com/user-attachments/assets/33d86cac-3360-4521-ae72-0c4f8aa9b56b" />

Proposal List

<img width="1567" height="465" alt="image" src="https://github.com/user-attachments/assets/7043f02d-27ea-430d-86ad-2f8b93c238c5" />






































