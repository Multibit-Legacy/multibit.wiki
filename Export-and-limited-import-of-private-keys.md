**MultiBit keys file format**


> > multiBit.keys,1                              < Magic text and version number of key file format

> > firstTransactionDate, yyyy-MMM-dd HH:mm:ss   < Time of first transaction (used in replaying the block chain)

> > encrypted, false                             < For future incorporation of encrypted private keys

> > <key to import 1>                            < Value of bitcoin key in dumpprivkey format

> > <key to import 2>                            < Any number of keys can be listed

> > <key to import 3>


Keys are in the same format as the Satoshi client dumpprivkey output i.e. Base58 encoded.


**Notes**

Private keys are output in clear text to an output file. 
(Produce an encrypted version when encryption routine well defined)
Strongly suggest the user puts them directly onto a USB/ Truecrypt volume

This specifies a flat file mainly because of MultiBitMerchant support (which can add thousands of keys to a wallet - the address bucket).   It would be good to option to be able to print out QR codes of the keys similar to bitaddress.org for wallets with smaller numbers of keys.

We currently need a 'wallet creation date' or 'earliest transaction date' so that we can replay the blocks like with 'reset blockchain and transactions' to resurrect a wallet.   This is in a human readable form to enable people to hand write these files if they want to import their own private keys.

Other private key formats that are around and would be worth being able to import:  Sipa, Hex,
