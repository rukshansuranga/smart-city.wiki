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



























