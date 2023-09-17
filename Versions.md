# 0.X
Version 0 is backend development with a loose command line user interface.
## Release 0.1 - Accounts and Transactions
1. Account Management - Accounts can be added or removed and have an associated category, include Savings, Checking, Moneymarket, Credit Card, and Loan.
2. Transaction Entering - Each entered monetary transaction will be associated with an account as either a credit or a debit.  They will also store the account, the date of the transaction, and an optional date of when the transaction cleared the institution's system. Queries will be built in to determine the amount of an account on a given date.
  i.  Recurring Transactions - Expected recurrent transactions can be scheduled, but will need to be verified before being automatically added to the database system, though future amount queries can be made to factor in expected transactions.  This will be useful for variable paychecks, utility bills, etc.

## Release 0.2 - Budgeting Basics
1. Create Budget Categories - Budgeting categories are buckets that funds and transactions will be applied to. these will have encompassing categories for things like _Hobby Spending_, _Everyday Expenses_, and _Loan Repayment_; with appropriate subcategories like _Paints and Supplies_, _Groceries_, and _Student Loans_
2. Grouping Transactions - A single transaction can be broken down into smaller partial transactions.  A trip to Walmart may involve the purchase of groceries, cleaning supplies, electronics, and a book so the transactions should be able to reflect these budgetary differences.

# V1.0
A Graphical User Interface.  Oh No.
