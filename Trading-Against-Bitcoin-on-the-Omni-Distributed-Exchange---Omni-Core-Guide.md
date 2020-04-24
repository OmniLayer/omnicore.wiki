This guide provides some simple instructions on how to interact with the Bitcoin Markets on the Omni protocol Distributed Exchange. 

General Prerequisite: A fully synced Omni Core Client v0.8+, an address holding bitcoin

Table Of Contents:
* Selling
  * [Posting a new Sell Offer](#selling-posting-a-new-sell-offer)
  * [Updating an existing Sell Offer](#selling-updating-an-existing-sell-offer)
  * [Canceling your Existing Sell Offer](#selling-canceling-your-existing-sell-offer)

* Buying
  * [Viewing Available Offers](#buying-viewing-available-offers)
  * [Accepting an Offer](#buying-accepting-an-offer)
  * [Paying for an Offer](#buying-paying-for-an-offer)


### Selling: Posting a new Sell Offer
Additional prerequisite: On the address holding bitcoin you also need the tokens you wish to post for sale. 

In order to create a new Sell Offer you need to use the command [omni_senddexsell](https://github.com/OmniLayer/omnicore/blob/master/src/omnicore/doc/rpc-api.md#omni_senddexsell)

`omni_senddexsell "fromaddress" propertyidforsale "amountforsale" "amountdesired" paymentwindow "minacceptfee" action`

For Example this command:
 * `$ omnicore-cli "omni_senddexsell" "123sellerswalletaddress45689abc" 1 "10" "0.75" 25 "0.00005" 1`

will create a new sell offer:
 * from the address `123sellerswalletaddress45689abc` 
 * for Property ID #`1` (Omni Tokens)
 * Selling `"10"` Property ID #1 (Omni Tokens)
 * Requesting a total of `"0.75"` bitcoins for all
 * Allowing a payment window of `25` blocks (The length of time a buyer has to send payment after sending their accept tx)
 * Requires the buyers payment tx to have a minimum miner fee of `"0.00005"` BTC
 * Action `1` = create new offer

**Note**: An Address can only have **1 Active Sell Offer** at a time, regardless of the propertyid being sold. Attempts to post additional sales from the same address will be invalid. 

### Selling: Updating an existing Sell Offer

Just like posting a new sale, the same command is also be used to 'update' an existing sell order with new information. 

Simply replace the action=`1` with action=`2` and send the new transaction with the new details

For Example this command:
 * `$ omnicore-cli "omni_senddexsell" "123sellerswalletaddress45689abc" 1 "5" "0.5" 25 "0.00005" 2`

will update our previous sell offer:
 * from the address `123sellerswalletaddress45689abc` 
 * for Property ID #`1` (Omni Tokens)
 * Selling `"5"` Property ID #1 (Omni Tokens)
 * Requesting a total of `"0.5"` bitcoins for all
 * Allowing a payment window of `25` blocks (The length of time a buyer has to send payment after sending their accept tx)
 * Requires the buyers payment tx to have a minimum miner fee of `"0.00005"` BTC
 * Action `2` = update offer

### Selling: Canceling your Existing Sell Offer
Just like posting a new sale, the same command is also be used to 'cancel' an existing sell order with new information. 

Simply replace the action=`1` with action=`3` and set the amount for sale and price to 0, the rest of the arguments, while required, are irrelevant. 

For Example this command:
 * `$ omnicore-cli "omni_senddexsell" "123sellerswalletaddress45689abc" 1 "0" "0" 25 "0.00005" 3`

will cancel our previous sell offer:
 * from the address `123sellerswalletaddress45689abc` 
 * for Property ID #`1` (Omni Tokens)
 * Selling `"0"` Property ID #1 (Omni Tokens)
 * Requesting a total of `"0"` bitcoins for all
 * Allowing a payment window of `25` blocks (The length of time a buyer has to send payment after sending their accept tx)
 * Requires the buyers payment tx to have a minimum miner fee of `"0.00005"` BTC
 * Action `3` = Cancel offer

### Buying: Viewing Available Offers
You can view the complete list of available offers using the [omni_getactivedexsells](https://github.com/OmniLayer/omnicore/blob/master/src/omnicore/doc/rpc-api.md#omni_getactivedexsells) command. 

For Example: 

```
omnicore-cli omni_getactivedexsells
[
  {
    "txid": "fb8573d6f7cd4b57e98625f4df0a818de36e76d7ea4bc500b55d9a60c5095228",
    "propertyid": 1,
    "seller": "1255GUS55xvs6rkiuEzgfT35jq4Kkk9gQL",
    "amountavailable": "1.00000000",
    "bitcoindesired": "1.00000000",
    "unitprice": "1.00000000",
    "timelimit": 100,
    "minimumfee": "0.00010000",
    "amountaccepted": "0.00000000",
    "accepts": [
    ]
  },
 ...,
 {
    "txid": "6a99305e39fb2874498a5503de7d191ff447472b19cad0be0e1ee3a8d0a57cb4",
    "propertyid": 2,
    "seller": "1rM1oMEFMfhPBo4kRaf2CMXf9XQCHyYWi",
    "amountavailable": "33.59857941",
    "bitcoindesired": "0.33937959",
    "unitprice": "0.01010101",
    "timelimit": 10,
    "minimumfee": "0.00010000",
    "amountaccepted": "0.00000000",
    "accepts": [
    ]
  }
]
```

In this output you can see the list of all current open offers and their available amounts and prices. 

If there is a specific sellers address you wish to view the command can filter the outputs using the sellers address

Example:
```
omnicore-cli omni_getactivedexsells "1rM1oMEFMfhPBo4kRaf2CMXf9XQCHyYWi"
[
  {
    "txid": "6a99305e39fb2874498a5503de7d191ff447472b19cad0be0e1ee3a8d0a57cb4",
    "propertyid": 2,
    "seller": "1rM1oMEFMfhPBo4kRaf2CMXf9XQCHyYWi",
    "amountavailable": "33.59857941",
    "bitcoindesired": "0.33937959",
    "unitprice": "0.01010101",
    "timelimit": 10,
    "minimumfee": "0.00010000",
    "amountaccepted": "0.00000000",
    "accepts": [
    ]
  }
]
```

### Buying: Accepting an Offer
After viewing the list of available Sell offers in the previous command if you wish to proceed with purchasing you must first send an accept transaction to the sellers address using the command [omni_senddexaccept](https://github.com/OmniLayer/omnicore/blob/master/src/omnicore/doc/rpc-api.md#omni_senddexaccept)

Purpose: The Accept transaction, when confirmed on the blockchain, is validated to determine if the seller still has the amount of tokens you wish to purchase available. 
If the seller does, then those tokens are reserved for the buyer for a period equal to the `"timelimit"` in the sell offer. This time limit refers to the number of blocks in which the final payment must be received for the reserved funds to be released and transferred to the buyer. 

For Example this command:
 * `$ omnicore-cli "omni_senddexsell" "123buyerswalletaddress45689abc1" "123sellerswalletaddress45689abc" 1 "3"`

will:
 * Reserve for purchase for the address `123buyerswalletaddress45689abc1` 
 * from the seller `"123sellerswalletaddress45689abc"`
 * for Property ID #`1` (Omni Tokens)
 * `"3"` Property ID #1 (Omni Tokens)

If the accept tx is confirmed valid and the funds are reserved they will be visible in the `accepts` data element in the output from the [omni_getactivedexsells](https://github.com/OmniLayer/omnicore/blob/master/src/omnicore/doc/rpc-api.md#omni_getactivedexsells) "123sellerswalletaddress45689abc"

Ex: 
```
omni_getactivedexsells 123sellerswalletaddress45689abc
[                                  // (array of JSON objects)
  {
    "txid" : "OriginalSaleTransactionID",
    "propertyid" : 1,                  
    "seller" : "123sellerswalletaddress45689abc",
    "amountavailable" : "2",  
    "bitcoindesired" : "0.5",
    "unitprice" : "0.1" ,    
    "timelimit" : 25,
    "minimumfee" : "0.00005",    
    "amountaccepted" : "3",
    "accepts": [                    
      {
        "buyer" : "123buyerswalletaddress45689abc1",               // (string) the Bitcoin address of the buyer
        "block" : 123456,                  // (number) the index of the block that contains the "accept" order
        "blocksleft" : 20,                 // (number) the number of blocks left to pay
        "amount" : "3.0"            // (string) the amount of tokens accepted and reserved
        "amounttopay" : "0.3"       // (string) the amount in bitcoins needed finalize the trade
      }
    ]
  }
```


### Buying: Paying for an Offer

**Note:** It is highly recommend that a buyer only attempt to send the payment when there is a large number of blocks remaining for the payment to be accepted. **Due to the volatile nature of the bitcoin blockchain, if a payment transaction gets delayed and doesn't confirm until after the reserved funds timelimit has expired, the payment is lost and the funds remain with the seller. THERE IS NO UNDO in this situation.** Please Proceed with Caution!

Once your accept transaction has been confirmed and you see the amount of tokens you wish to buy are reserved for you (See previous command). You can complete the purchase by using the [omni_senddexpay](https://github.com/OmniLayer/omnicore/blob/master/src/omnicore/doc/rpc-api.md#omni_senddexpay) command. 
**IMPORTANT** Final Payment MUST BE SENT USING THE `omni_senddexpay` command as sending payment from any other non Omni Supporting wallet/interface could result in a complete loss of funds. 

For example: 
 * `$ omnicore-cli "omni_senddexsell" "123buyerswalletaddress45689abc1" "123sellerswalletaddress45689abc" 1 "0.3"`

will send a payment of `"0.3"` bitcoins, for the PropertyID #`1` that the seller `"123sellerswalletaddress45689abc"` currently has reserved for the buyer `"123buyerswalletaddress45689abc1"`

Once the transaction confirms before the timelimit expires the reserved funds will be released to the buyer and the sale is complete. 

If the payment is not received (Confirmed on the blockchain) before the timelimit expires then the reserved funds are released back to the seller and available for someone else to purchase. 

