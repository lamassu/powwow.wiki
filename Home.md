Structure
=======

topic
-----

* id is uuid
* clients will have to know the specific uuids
* [ bin, ... ]

bin
---

* a bin is unique to a single thread running the client
* id is uuid
* counter strictly increases on each new message
* keyring
* k/v records

keyring
--------

secret key for bin is encrypted to all subscribers' public keys

k/v store
----------

* records are {key, value}
* key is {binId, counter}
* values are records encrypted with bin secret key

API
===

```
getTopicBins([ topicId, ... ]) -> [ {topicId, binId, lastCounter}, ... ]
getBinKey(binId, userId) -> {encrypted bin key}
getBinRecs(binId, lastCounter) -> [ {rec}, ... ]
```

Client Operations
=================

Just got online, sync everything up
-----------------------------------

```
forEach topicKey:
  getTopicBins(topicKeys) -> binHeaders
  forEach binHeader in binHeaders:
    cachedLastCounter(binHeader.id) -> lastCounter
    if !lastCounter || binHeader.lastCounter > lastCounter:
      getBinRecs(binHeader.id, lastCounter) -> binRecs
      if !lastCounter:
        getBinKey(binHeader.id, userId) -> encryptedBinKey
        decrypt(publicKey, encrytpedBinKey) -> binSecret 
        cacheBinSecret(binId, binSecret)
      decryptAndCache(binRecs)
```

