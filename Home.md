Structure
=======

topic
-----

* id is uuid
* clients will have to know the specific uuids
* [ bin, ... ]
* topicHash is sha256 hash of sorted binIds in topic

bin
---

* a bin is unique to a single thread running the client
* id is uuid
* counter strictly increases on each new message
* time created -- set by servers, not authoritative, just used to help reduce old bin downloads. 
Servers should not consider this an exact value, and should add a delta when retrieving records. 
Clients are only up-to-date when their topicHashes match the server's.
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

user
----

**user** is an entity authorized to to have a role in the system. This does not include the storage service, which sees only userIds, not public keys.

* id is uuid
* public key (known to other users)
* private key

API
===

```
getTopicBins([ {topicId, topicHash, lastTimestamp}, ... ]) -> 
  [ {topicId, binId, lastCounter}, ... ]

getBinKey(binId, userId) -> {encrypted bin key}

getBinRecs(binId, lastCounter) -> [ {rec}, ... ]

putBin(binId, topicId, keyring) -> 200 Success

# Keep trying to post on failure, this is idempotent.
# However, all records must be in order, and client
# can't skip a counter number.
putBinRecs(binId, [ {rec}, ... ]) -> 200 Success
```

Client Operations
=================

Retrieve latest records
-----------------------

*This works for booting up for the first time, too.*

```
getTopicBins([ {topicId, topicHash, lastTimestamp}, ... ]) -> binHeaders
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


  
