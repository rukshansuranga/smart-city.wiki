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
*   Status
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
*   Status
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
*   VoteType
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
*   Status
*   StartDate
*   EndDate
*   ResponsibleDepartment
*   META



























