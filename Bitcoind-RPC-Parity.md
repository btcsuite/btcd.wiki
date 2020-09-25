
Below is a comparison of [bitcoind](https://github.com/bitcoin/bitcoin) and btcd from rpc perspective. There has been much discussion on methods that should not be ported [here](https://github.com/btcsuite/btcd/issues/1546), but for the most part, parity is desirable - especially in the rpcclient. 

_Note:_ A bunch of these probably are as simple as a command name change (e.g. account->label in wallet rpc's). These are included anyway

X marks a feature is complete.

# Blockchain

| Method                                                                        | Server | Client | PR (Client) | PR (Server) | Issue |
|-------------------------------------------------------------------------------|--------|--------|-------------|-------------|-------|
| [getbestblockhash](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getbestblockhash/)           | x      | x      |             |             |       |
| [getblock](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getblock/)                           | x      | x      |             |             |       |
| [getblockchaininfo](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getblockchaininfo/)         | x      | x      |             |            [#1630](https://github.com/btcsuite/btcd/issues/1630) |       |
| [getblockcount](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getblockcount/)                 | x      | x      |             |             |       |
| [getblockfilter](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getblockfilter/)               |        |        |             |             |       |
| [getblockhash](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getblockhash/)                   | x      | x      |             |             |       |
| [getblockheader](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getblockheader/)               | x      | x      |             |             |       |
| [getblockstats](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getblockstats/)                 |        |      x  |        |            [#1630](https://github.com/btcsuite/btcd/issues/1630)|       |
| [getchaintips](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getchaintips/)                   |        | x      |             |             |       |
| [getchaintxstats](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getchaintxstats/)             |   x     |        |             |             |       |
| [getdifficulty](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getdifficulty/)                 | x      | x      |             |             |       |
| [getmempoolancestors](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getmempoolancestors/)     |        |        |             |             |       |
| [getmempooldescendants](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getmempooldescendants/) |        |        |             |             |       |
| [getmempoolentry](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getmempoolentry/)             |        | x      |             |             | [#1522](https://github.com/btcsuite/btcd/issues/1522) |
| [getmempoolinfo](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getmempoolinfo/)     | x      | x      |             | [#1586](https://github.com/btcsuite/btcd/issues/1586)            |       |
| [getrawmempool](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/getrawmempool/)       | x      | x      |             |             |       |
| [gettxout](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/gettxout/)                 | x      | x      |             |             |       |
| [gettxoutproof](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/gettxoutproof/)       |        |        |             |             |       |
| [gettxoutsetinfo](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/gettxoutsetinfo/)   |        | x      |             |             |       |
| [preciousblock](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/preciousblock/)       |        | x      |             |             |       |
| [pruneblockchain](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/pruneblockchain/)   |        |        |             |             |       |
| [savemempool](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/savemempool/)           |        |        |             |             |       |
| [scantxoutset](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/scantxoutset/)         |        |        |             |             |       |
| [verifychain](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/verifychain/)           | x      | x      |             |             |       |
| [verifytxoutproof](https://bitcoincore.org/en/doc/0.20.0/rpc/blockchain/verifytxoutproof/) |        | x      |             |             |       |

# Control
| Method                                                     | Server | Client | PR (Client) | PR (Server) | Issue |
|------------------------------------------------------------|--------|--------|-------------|-------------|-------|
| [getmemoryinfo](https://bitcoincore.org/en/doc/0.20.0/rpc/control/getmemoryinfo/) |        |        |             |             |       |
| [getrpcinfo](https://bitcoincore.org/en/doc/0.20.0/rpc/control/getrpcinfo/)       |        |        |             |             |       |
| [help](https://bitcoincore.org/en/doc/0.20.0/rpc/control/help/)                   | x      | x      |             |             |       |
| [logging](https://bitcoincore.org/en/doc/0.20.0/rpc/control/logging/)             |        |        |             |             |       |
| [stop](https://bitcoincore.org/en/doc/0.20.0/rpc/control/stop/)                   | x      | x      |             |             |       |
| [uptime](https://bitcoincore.org/en/doc/0.20.0/rpc/control/uptime/)               | x      | x      |             |             |       |

# Mining
| Method                                                                    | Server | Client | PR (Client) | PR (Server) | Issue |
|---------------------------------------------------------------------------|--------|--------|-------------|-------------|-------|
| [getblocktemplate](https://bitcoincore.org/en/doc/0.20.0/rpc/mining/getblocktemplate/)           | [x](https://github.com/btcsuite/btcd/pull/1629)      | x      |             |             |       |
| [getmininginfo](https://bitcoincore.org/en/doc/0.20.0/rpc/mining/getmininginfo/)                 | x      | x      |             |             |       |
| [getnetworkhashps](https://bitcoincore.org/en/doc/0.20.0/rpc/mining/getnetworkhashps/)           | x      | x      |             |             |       |
| [prioritisetransaction](https://bitcoincore.org/en/doc/0.20.0/rpc/mining/prioritisetransaction/) |        |        |             |             |       |
| [submitblock](https://bitcoincore.org/en/doc/0.20.0/rpc/mining/submitblock/)                     | x      | x      |             |             |       |
| [submitheader](https://bitcoincore.org/en/doc/0.20.0/rpc/mining/submitheader/)                   |        |        |             |             |       |

# Network

| Method                                                               | Server | Client | PR (Client) | PR (Server)                                                  | Issue |
|----------------------------------------------------------------------|--------|--------|-------------|--------------------------------------------------------------|-------|
| [addnode](https://bitcoincore.org/en/doc/0.20.0/rpc/network/addnode/)                       | x      | x      |             |                                                              |       |
| [clearbanned](https://bitcoincore.org/en/doc/0.20.0/rpc/network/clearbanned/)               |        |        |             |                                                              |       |
| [disconnectnode](https://bitcoincore.org/en/doc/0.20.0/rpc/network/disconnectnode/)         |        |        |             |                                                              |       |
| [getaddednodeinfo](https://bitcoincore.org/en/doc/0.20.0/rpc/network/getaddednodeinfo/)     | x      | x      |             | This is implemented, but appears to have a bug fixed by [#800](https://github.com/btcsuite/btcd/issues/800) |       |
| [getconnectioncount](https://bitcoincore.org/en/doc/0.20.0/rpc/network/getconnectioncount/) | x      | x      |             |                                                              |       |
| [getnettotals](https://bitcoincore.org/en/doc/0.20.0/rpc/network/getnettotals/)             | x      | x      |             |                                                              |       |
| [getnetworkinfo](https://bitcoincore.org/en/doc/0.20.0/rpc/network/getnetworkinfo/)         | x      | x      |             |                                                              |       |
| [getnodeaddresses](https://bitcoincore.org/en/doc/0.20.0/rpc/network/getnodeaddresses/)     |        |        |      [#1590](https://github.com/btcsuite/btcd/issues/1590)       |  [#1590](https://github.com/btcsuite/btcd/issues/1590)                                                            |       |
| [getpeerinfo](https://bitcoincore.org/en/doc/0.20.0/rpc/network/getpeerinfo/)               | x      | x      |             |                                                              |       |
| [listbanned](https://bitcoincore.org/en/doc/0.20.0/rpc/network/listbanned/)                 |        |        |             |                                                              |       |
| [ping](https://bitcoincore.org/en/doc/0.20.0/rpc/network/ping/)                             | x      | x      |             |                                                              |       |
| [setban](https://bitcoincore.org/en/doc/0.20.0/rpc/network/setban/)                         |        |        |             |                                                              |       |
| [setnetworkactive](https://bitcoincore.org/en/doc/0.20.0/rpc/network/setnetworkactive/)     |        |        |             |                                                              |       |

# Raw Transactions

| Method                                                                                     | Server | Client | PR (Client) | PR (Server) | Issue |
|--------------------------------------------------------------------------------------------|--------|--------|-------------|-------------|-------|
| [analyzepsbt](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/analyzepsbt/)                             |        |        |             |             |       |
| [combinepsbt](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/combinepsbt/)                             |        |        |             |             |       |
| [combinerawtransaction](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/combinerawtransaction/)         |        |        |             |             |       |
| [converttopsbt](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/converttopsbt/)                         |        |        |             |             |       |
| [createpsbt](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/createpsbt/)                               |        |        |             |             |       |
| [createrawtransaction](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/createrawtransaction/)           | x      | x      |             |             |       |
| [decodepsbt](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/decodepsbt/)                               |        |        |             |             |       |
| [decoderawtransaction](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/decoderawtransaction/)           | x      | x      |             |             |       |
| [decodescript](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/decodescript/)                           | x      | x      |             |             |       |
| [finalizepsbt](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/finalizepsbt/)                           |        |        |             |             |       |
| [fundrawtransaction](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/fundrawtransaction/)               |   x     |        |             |             |       |
| [getrawtransaction](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/getrawtransaction/)                 | x      | x      |             |             |       |
| [joinpsbts](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/joinpsbts/)                                 |        |        |             |             |       |
| [sendrawtransaction](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/sendrawtransaction/)               |        | x      |             |             |       |
| [signrawtransactionwithkey](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/signrawtransactionwithkey/) |        |        |             |             |       |
| [testmempoolaccept](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/testmempoolaccept/)                 | x      | x      |             |             |       |
| [utxoupdatepsbt](https://bitcoincore.org/en/doc/0.20.0/rpc/rawtransactions/utxoupdatepsbt/)                       | x      | x      |             |             |       |

# Util

| Method                                                                    | Server | Client | PR (Client) | PR (Server) | Issue |
|---------------------------------------------------------------------------|--------|--------|-------------|-------------|-------|
| [createmultisig](https://bitcoincore.org/en/doc/0.20.0/rpc/util/createmultisig/)                 |        |        |             |             |       |
| [deriveaddresses](https://bitcoincore.org/en/doc/0.20.0/rpc/util/deriveaddresses/)               |        |   [x](https://github.com/btcsuite/btcd/pull/1631)     |             |             |       |
| [estimatesmartfee](https://bitcoincore.org/en/doc/0.20.0/rpc/util/estimatesmartfee/)             |        |   x     |        |             |  |
| [getdescriptorinfo](https://bitcoincore.org/en/doc/0.20.0/rpc/util/getdescriptorinfo/)           |        |        |      [#1578](https://github.com/btcsuite/btcd/issues/1578)       |             |       |
| [signmessagewithprivkey](https://bitcoincore.org/en/doc/0.20.0/rpc/util/signmessagewithprivkey/) |        |        |         [#1585](https://github.com/btcsuite/btcd/issues/1585)    |             |       |
| [validateaddress](https://bitcoincore.org/en/doc/0.20.0/rpc/util/validateaddress/)               | x      | x      |             |    Not currently in parity (see [#1613](https://github.com/btcsuite/btcd/pull/1613))        |       |
| [verifymessage](https://bitcoincore.org/en/doc/0.20.0/rpc/util/verifymessage/)                   | x      | x      |             |             |       |

# Address
_Note: server is not applicable here since that's in a different repo, I've also left Issue blank on these since issues are scattered across repos. I've left the column here so we can add in as we go_


| Method                                                                                  | Client | PR (Client) | Issue |
|-----------------------------------------------------------------------------------------|--------|-------------|-------|
| [abandontransaction](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/abandontransaction/)                     |        |             |       |
| [abortrescan](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/abortrescan/)                                   |        |             |       |
| [addmultisigaddress](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/addmultisigaddress/)                     | x      |             |       |
| [backupwallet](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/backupwallet/)                                 | x      |             |       |
| [bumpfee](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/bumpfee/)                                           |        |             |       |
| [createwallet](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/createwallet/)                                 |        |             |       |
| [dumpprivkey](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/dumpprivkey/)                                   | x      |             |       |
| [dumpwallet](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/dumpwallet/)                                     | x      |             |       |
| [encryptwallet](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/encryptwallet/)                               | x      |             |       |
| [getaddressesbylabel](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/getaddressesbylabel/)                   |        |             |       |
| [getaddressinfo](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/getaddressinfo/)                             |  [x](https://github.com/btcsuite/btcd/pull/1633)     |             |       |
| [getbalance](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/getbalance/)                                     | x      |             |       |
| [getbalances](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/getbalances/)                                   |  x      |             |       |
| [getnewaddress](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/getnewaddress/)                               | x      |             |  [#1567](https://github.com/btcsuite/btcd/pull/1567)     |
| [getrawchangeaddress](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/getrawchangeaddress/)                   | x      |             |       |
| [getreceivedbyaddress](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/getreceivedbyaddress/)                 | x      |             |       |
| [getreceivedbylabel](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/getreceivedbylabel/)                     |        |             |       |
| [gettransaction](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/gettransaction/)                             | x      |             |       |
| [getunconfirmedbalance](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/getunconfirmedbalance/)               | x      |             |       |
| [getwalletinfo](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/getwalletinfo/)                               | x      |             |  [#1638](https://github.com/btcsuite/btcd/pull/1638)     |
| [importaddress](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/importaddress/)                               |        |             |       |
| [importmulti](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/importmulti/)                                   |        |           [#1584](https://github.com/btcsuite/btcd/issues/1584)  |       |
| [importprivkey](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/importprivkey/)                               | x      |             |       |
| [importprunedfunds](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/importprunedfunds/)                       |        |             |       |
| [importpubkey](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/importpubkey/)                                 |        |             |       |
| [importwallet](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/importwallet/)                                 | x      |             |       |
| [keypoolrefill](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/keypoolrefill/)                               | x      |             |       |
| [listaddressgroupings](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/listaddressgroupings/)                 | x      |             |       |
| [listlabels](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/listlabels/)                                     |        |             |       |
| [listlockunspent](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/listlockunspent/)                           | x      |             |       |
| [listreceivedbyaddress](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/listreceivedbyaddress/)               | x      |             |       |
| [listreceivedbylabel](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/listreceivedbylabel/)                   | x      |             |       |
| [listsinceblock](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/listsinceblock/)                             | [x](https://github.com/btcsuite/btcd/pull/1451)      |             |       |
| [listtransactions](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/listtransactions/)                         | [x](https://github.com/btcsuite/btcd/pull/1626)      |             |       |
| [listunspent](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/listunspent/)                                   | x      |             |       |
| [listwalletdir](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/listwalletdir/)                               |        |             |       |
| [listwallets](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/listwallets/)                                   |        |             |       |
| [loadwallet](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/loadwallet/)                                     |        |             |       |
| [lockunspent](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/lockunspent/)                                   | x      |             |       |
| [removeprunedfunds](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/removeprunedfunds/)                       |        |             |       |
| [rescanblockchain](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/rescanblockchain/)                         |        |             |       |
| [sendmany](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/sendmany/)                                         | x      |             |       |
| [sendtoaddress](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/sendtoaddress/)                               | x      |             |       |
| [sethdseed](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/sethdseed/)                                       |        |             |       |
| [setlabel](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/setlabel/)                                         |        |             |       |
| [settxfee](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/settxfee/)                                         | x      |             |       |
| [setwalletflag](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/setwalletflag/)                               |        |             |       |
| [signmessage](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/signmessage/)                                   | x      |             |       |
| [signrawtransactionwithwallet](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/signrawtransactionwithwallet/) |        |             |   [#1561](https://github.com/btcsuite/btcd/pull/1561)    |
| [unloadwallet](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/unloadwallet/)                                 |        |             |       |
| [walletcreatefundedpsbt](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/walletcreatefundedpsbt/)             |        |         [#1573](https://github.com/btcsuite/btcd/issues/1573)     |  [#1596](https://github.com/btcsuite/btcd/pull/1596)     |
| [walletlock](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/walletlock/)                                     | x      |             |       |
| [walletpassphrase](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/walletpassphrase/)                         | x      |             |       |
| [walletpassphrasechange](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/walletpassphrasechange/)             | x      |             |       |
| [walletprocesspsbt](https://bitcoincore.org/en/doc/0.20.0/rpc/wallet/walletprocesspsbt/)                       |        |       [#1573](https://github.com/btcsuite/btcd/issues/1573)      | [#1596](https://github.com/btcsuite/btcd/pull/1596)      |

# zmq
_Note: server is not applicable here since btcd does not implement zmq
| Method                                                                                  | Client | PR (Client) | Issue |
|-----------------------------------------------------------------------------------------|--------|-------------|-------|
| [getzmqnotifications](https://bitcoincore.org/en/doc/0.20.0/rpc/zmq/getzmqnotifications/)                    |        |     [#1587](https://github.com/btcsuite/btcd/pull/1587)       |       |