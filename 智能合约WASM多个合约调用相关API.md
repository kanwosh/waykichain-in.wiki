
# 智能合约WASM多个合约调用相关API

---

## 同时调用多个合约，并上链

### 调用多个合约 genunsignedtxraw+submitwasmcontractcalltx

**Parameters**

`genunsignedtxraw submitwasmcontractcalltx '{ "sender", "fee" "height" "transactions"}' `  

Arguments:

`sender`                (string, required),  在这个钱包中发起合约的address 
 
`fee`:                      (string, required), 总的手续费用  

`height`:               (string, required),  最新的块高度（250个块高度的容错）  

`transactions`:     
```
contract:  合约生成的regid  

action:  调用的合约的ACTION  

data:  ACTION：需要的参数  

```

**Result**  
`txhash`             (string) 调用合约交易的哈希  

`unsigned_txraw`     (string) 调用合约的签名  

**Examples**  
```
// Request
root@0e7612ac5bc5:/tmp/wasm# coind genunsignedtxraw submitwasmcontractcalltx '{"sender":"0-1","fee":"WICC:10000000:sawi","height":47180,"transactions":[{"contract":"0-800","action":"transfer", "data":["0-1","0-2","0.10000000 WICC", "xxx"]}]}'

// Response  
{
       "txid" : "a931f93a7728903002642bd174efbaef0ce31a836d5a7b25b5d4e27e4d7ec0eb",
       "unsigned_txraw" : "640190fa18020001045749434383e1ac0001852080cce5ce84d4b6feff00010180e0d7c8e980a692a970240100000000000000020000000000000080969800000000000857494343000000037878780000"
}
```

### 签名signtxraw  
**Parameters**   

`signtxraw "str" "addr" `

签名交易  

Arguments:  
`str`:  (string, required) 哈希数据。不超过65K。生成的签名raw  

`signer_address `: (array, required) 签名者的地址  
```
[
  "address"  (string) WICC address
  ...,
]
```

**Examples**
```
// Request
root@8b8db19c4e32:/opt/wicc# coind signtxraw "640190fa18020001045749434383e1ac0001852080cce5ce84d4b6feff00010180e0d7c8e980a692a970240100000000000000020000000000000080969800000000000857494343000000037878780000" '["0-1"]'

// Respond
{
    "rawtx" : "640190fa18020001045749434383e1ac0001852080cce5ce84d4b6feff00010180e0d7c8e980a692a970240100000000000000020000000000000080969800000000000857494343000000037878780046304402201d90f6465a28eb9ec8443e9a1e3a485a55daa58d31a6f45856c41cd52bb59bce02207922b47879f6f7db569e8e19e6d667ca1b97fe4103ae453fba730e7dc50b2bd6",
    "signed_count" : 1,
    "signed_list" : [
        {
            "addr" : "wLKf2NqwtHk3BfzK5wMDfbKYN1SC3weyR4",
            "regid" : "0-1",
            "signature" : "304402201d90f6465a28eb9ec8443e9a1e3a485a55daa58d31a6f45856c41cd52bb59bce02207922b47879f6f7db569e8e19e6d667ca1b97fe4103ae453fba730e7dc50b2bd6"
        }
    ]
}

```


### 上链 submittxraw 
---

**Parameters**  

`submittxraw "rawtx" ["signatures"]`

`submit raw transaction (hex format)`

Arguments:  
`rawtx`            (string, required),  调用合约的签名  

`signatures`:      (array, optional), 签名信息的json数组:
``` 
[
  {
     "addr": "address" (string, required) 签名的地址  

     "signature": "hex str" (string, required)签名的signature   
  }
      ,...
]
```


**Examples**
```
// Request
root@8b8db19c4e32:/opt/wicc# coind submittxraw "640190fa18020001045749434383e1ac0001852080cce5ce84d4b6feff00010180e0d7c8e980a692a970240100000000000000020000000000000080969800000000000857494343000000037878780046304402201d90f6465a28eb9ec8443e9a1e3a485a55daa58d31a6f45856c41cd52bb59bce02207922b47879f6f7db569e8e19e6d667ca1b97fe4103ae453fba730e7dc50b2bd6"


// Response
{
    "txid" : "4606a25f0ba3ac84ff598bd9883a01e77ea3b2a750a7427d0d63cae2a978f74f",
    "tx_trace" : {
        "trx_id" : "4606a25f0ba3ac84ff598bd9883a01e77ea3b2a750a7427d0d63cae2a978f74f",
        "elapsed" : 1440,
        "burned_fuel" : 32110,
        "fuel_rate" : 1,
        "minimum_fee" : 100000,
        "traces" : [
            {
                "trx_id" : "4606a25f0ba3ac84ff598bd9883a01e77ea3b2a750a7427d0d63cae2a978f74f",
                "receiver" : "0-800",
                "trx" : {
                    "contract" : "0-800",
                    "action" : "transfer",
                    "authorization" : [
                        {
                            "account" : "0-1",
                            "permission" : "wasmio_owner"
                        }
                    ],
                    "data" : {
                        "from" : "0-1",
                        "to" : "0-2",
                        "quantity" : "0.10000000 WICC",
                        "memo" : "xxx"
                    }
                },
                "inline_traces" : [
                    {
                        "trx_id" : "4606a25f0ba3ac84ff598bd9883a01e77ea3b2a750a7427d0d63cae2a978f74f",
                        "receiver" : "0-1",
                        "trx" : {
                            "contract" : "0-800",
                            "action" : "transfer",
                            "authorization" : [
                                {
                                    "account" : "0-1",
                                    "permission" : "wasmio_owner"
                                }
                            ],
                            "data" : {
                                "from" : "0-1",
                                "to" : "0-2",
                                "quantity" : "0.10000000 WICC",
                                "memo" : "xxx"
                            }
                        }
                    },
                    {
                        "trx_id" : "4606a25f0ba3ac84ff598bd9883a01e77ea3b2a750a7427d0d63cae2a978f74f",
                        "receiver" : "0-2",
                        "trx" : {
                            "contract" : "0-800",
                            "action" : "transfer",
                            "authorization" : [
                                {
                                    "account" : "0-1",
                                    "permission" : "wasmio_owner"
                                }
                            ],
                            "data" : {
                                "from" : "0-1",
                                "to" : "0-2",
                                "quantity" : "0.10000000 WICC",
                                "memo" : "xxx"
                            }
                        }
                    }
                ]
            }
        ]
    }

```
