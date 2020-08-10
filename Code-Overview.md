This page details the NewBank codebase.

# Client

## Client Hanlder

###  Initial Menu
This menu is presented to users when they start the application
1. Login
2. RegisterNewCustomer
9. Quit

###  User Menu
The NewBank application will have a menu offered via command line interface. The menu will contain an indexed list of features that are available to the user. This will force the user to interact with the application via the menu, take care off input handling and make the UX better. The menu will contain the following options:
1. ShowMyAccounts
2. NewAccount
3. Move
4. Pay
5. CustomerDetails
6. UpdateCustomerDetails
9. Quit

### PAY command
Allow a user to pay his payees that have an account with NewBank by providing a command PAY followed by the name of the person or company, followed by amount.

Command syntax: PAY 'Recipient' 'Amount' 'Outgoing Account'

# Server
