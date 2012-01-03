Output private keys in clear text to an output file.
Strongly suggest the user puts them directly onto a USB/ Truecrypt volume

We have gone with a flat file rather than printing QR codes mainly because of MultiBitMerchant support (which can add thousands of keys to a wallet - the address bucket)

Also add in a 'wallet creation date' / 'earliest transaction date' so that we can replay the blocks like with 'reset blockchain and transactions' to resurrect a wallet.   Put this in a human readable form to enable people to hand write these files if they want to and import private keys.

Add in the path name of the wallet ?? - might be more trouble than it is worth.


Add in a magic text and a version number into the export text file.

Private key formats:  Sipa, Hex, Base64 format