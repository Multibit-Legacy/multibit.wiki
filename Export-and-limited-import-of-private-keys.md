**MultiBit private key file format**

This is the proposed format of the MultiBit private key file:

1) Text file, ASCII encoded. 
2) One key per line (empty lines and lines starting with '#' being ignored).
3) Format of keys:
\<base58 encoded private key\>[\<any number of whitespace\>[\<key createdAt in UTC format\>]] 
4) Any number of keys may be included in the key file, one per line.
5) If createdAt is missing this means it is unknown.


**Notes on file format**
 Blockchain has to most likely to be rewound back to the Genesis in this case. 
1) First line contains: Magic text to identify the file and the version number of the key file format. Current version number is "1".

2) Second line contains: Date and time of the first transaction for the private keys given. This is used in replaying the block chain after private key import.  It is UTC time but without the 'T' just before the time part.

3) Third Line contains: The 'encrypted' property is for future incorporation of encrypted private keys once a bitcoinj-wide standard for encrypted private keys is decided.

4) Keys are in the same format as the Satoshi client dumpprivkey output i.e. Base58 encoded. In bitcoinj they will be produced and parsed by the class DumpedPrivateKey.

5) Any number of private keys can be listed.


**General Notes**

Initially private keys are output in clear text to an output file. Produce an encrypted version when encryption routine well defined.

Strongly suggest the user puts them directly onto a USB/ Truecrypt volume.

This specifies a flat file mainly because of MultiBitMerchant support (which can add thousands of keys to a wallet - the address bucket).   It would be a good option to be able to print out QR codes of the keys similar to bitaddress.org for wallets with smaller numbers of keys.   Freemoney suggested adding the 'firstTransactionDate' to the QR code / key swatch to enable automatic update of a MultiBit wallet.

We currently need a 'first transaction date' so that we can replay the blocks in a similar manner to 'reset blockchain and transactions' to resurrect a wallet.   This is in a human readable form to enable people to hand craft these files if they want to import their own private keys.

Have a default private key file name suggested to the user of "name of wallet file.key" . E.g. if the wallet is called 'multibit.wallet' suggest a key file name of 'multibit.key'.


Other private key formats that are around and would be worth being able parse on import:  Sipa, Hex,
