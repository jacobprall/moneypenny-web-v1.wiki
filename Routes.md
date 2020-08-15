
* ## Frontend
  * /
    * Components Rendered
      * Splash Page Component
        * nav_bar component
        * splash_main
          * splash_hero component
          * splash_cards component
        * footer component
    * /login
      * Components Rendered
         * login container component
         * session form component
         * footer component
    * /signup
      * Components Rendered
         * sign up container component
         * session form component
         * footer component
    * /accounts
      * Components Rendered
        * header_nav component
        * account_index_container component
        * account_line_item component
        * transactions_index_container component
        * transaction_line_item component
        * transaction_search component
      * Conditionally rendered
        * accounts_form_container component
        * transactions_form component
    * /accounts/accountId
      * Components Rendered
        * account_index_container component
        * account_show component
        * transaction_index_container component
        * transaction_line_item component
      * Conditionally rendered
        * accounts_form container component
        * transactions_form component
    * /goals
      * Components Rendered
        * goal_index component
        * goal_item component
      * Conditionally Rendered
        * goal_form component
    * /bills
      * Components Rendered
        * bills_index component
        * bills_item component
      * Conditionally Rendered
        * bills_form component

* Backend
  * POST /api/session
    * log in
  * DELETE /api/session
    * log out
  * POST /api/users
    * sign up
  * GET /api/accounts
    * fetch all accounts
  * POST /api/accounts
    * create an account
  * PATCH /api/accounts
    * edit account
  * GET /api/accounts/accountId
    * show all transactions for one account
  * GET /api/transactions
    * fetch all transactions for one account
  * GET /api/transactions/transactionId
    * fetch single transaction details
  * POST /api/transactions
    * create a transaction
  * PATCH /api/transactions/transactionId
    * edit a transaction
  * DELETE /api/transactions/transactionId
    * edit a transaction
  * GET /api/goals
    * fetch all goals 
  * GET /api/goals/goalId
    * fetch single goal's details
  * POST /api/goals
    * create a goal
  * PATCH /api/goals/goalId
    * edit a goal
  * DELETE /api/goals/goalId
    * delete a goal
  * GET /api/bills
    * fetch all bills 
  * GET /api/bills/billId
    * fetch single bill's details
  * POST /api/bills
    * create a bill
  * PATCH /api/bills/billId
    * edit a bill
  * DELETE /api/bills/billId
    * delete a bill
