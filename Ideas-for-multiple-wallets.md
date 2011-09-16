Replace the 'Open Wallets...' on the task bar with 'My Wallets'

Clicking this gives a list of all your wallets, each displaying:

* a radio button indicating the active wallet
* the wallet file name
* a wallet description
* the current wallent balance
* a second line indicating the most recent transaction with: date, description, credit/ debit, amount

Clicking the radio button switches which wallet is the 'active wallet'.   This is the wallet whose balance is shown at the top and the wallet to which the receive/send/transactions refer to,

The 'Wallet: <name of wallet>' would change to 'Active wallet <a  combo box with the wallet filename in>'


### Implementation details
MultiBitService/the corresponding bitcoin classes would need to be improved to handle add/ delete wallet listeners properly.   This would also be the time to fix having to reinstantiate MultiBitService when switching wallets, which restarts the PeerGroup and is inefficient.

There are also required changes to the [storage of wallets](Ideas for Wallet Storage).