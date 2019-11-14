# Actions available:
## Creating new NFTs
### create:
Creates a new NFT. A creation fee of 100 ENG is required.
* requires active key: yes

* can be called by: Steem account

* parameters:
  * name (string): name of the token (letters, numbers, whitespace only, max length of 50)
  * symbol (string): symbol of the token (uppercase letters only, max length of 10)
  * **(optional)** url (string): url of the project (max length of 255)
  * **(optional)** maxSupply (string): maximum supply for the token (between 1 and 9,007,199,254,740,991). If maxSupply is not specified, then the supply will be unlimited.
  * **(optional)** authorizedIssuingAccounts (array of string): a list of Steem accounts which are authorized to issue new tokens on behalf of the NFT owner. If no list is provided, then the NFT owner (the account that calls create) will be the only such authorized account by default.
  * **(optional)** authorizedIssuingContracts (array of string): a list of smart contracts which are authorized to issue new tokens on behalf of the NFT owner. If no list is provided, then no smart contracts will be authorized as such.

* examples:
```
{
    "contractName": "nft",
    "contractAction": "create",
    "contractPayload": {
        "symbol": "TESTNFT",
        "name": "My Test NFT",
        "url": "https://mynft.com"
        "maxSupply": "1000"
    }
}

{
    "contractName": "nft",
    "contractAction": "create",
    "contractPayload": {
        "symbol": "TESTNFT",
        "name": "My Test NFT",
        "url": "https://mynft.com"
        "maxSupply": "1000",
        "authorizedIssuingAccounts": [ "cryptomancer","aggroed","harpagon" ],
        "authorizedIssuingContracts": [ "mycontract","myothercontract" ]
    }
}
```

# Tables available:
