Replace the 'Open Wallets...' on the task bar with 'My Wallets'

Clicking this gives a list of all your wallets, each displaying:

* a radio button indicating the active wallet
* a wallet nick name ???
* the wallet file name
* a wallet description
* the current wallent balance
* a second line indicating the most recent transaction with: date, description, credit/ debit, amount

Clicking the radio button switches which wallet is the 'active wallet'.   This is the wallet whose balance is shown at the top and the wallet to which the receive/send/transactions refer to,

The 'Wallet: _name of wallet_' would change to 'Active wallet _a combo box with the wallet filename in_'


### Implementation details
MultiBitService and the corresponding bitcoin classes would need to be improved to handle add/ delete wallet listeners properly.   This would also be the time to fix having to reinstantiate MultiBitService when switching wallets, which restarts the PeerGroup and is inefficient.

There are also required changes to the [storage of wallets](Ideas-for-wallet-storage).

Here are some ideas for coping for when [there are two instances of MultiBit running](Ideas for when there are two instances of MultiBit running).