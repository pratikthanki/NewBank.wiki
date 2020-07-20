This page details the NewBank codebase.

# Client

## Client Hanlder

###  User Menu
The NewBank application will have a menu offered via command line interface. The menu will contain an indexed list of features that are available to the user. This will force the user to interact with the application via the menu, take care off input handling and make the UX better. The menu will contain the following options:
1. SHOWMYACCOUNTS
2. NEWACCOUNT
3. MOVE
4. PAY
Note: PAY functinality has not been implemetned yet, therefore it is not supported in the menu.

### PAY command
Allow a user to pay his payees that have an account with NewBank by providing a command PAY followed by the name of the person or company, followed by amount.

Command syntax: PAY <Recipient> <Amount> <Outgoing Account>

# Server
