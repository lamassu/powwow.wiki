Structure
=======

topic
-----

* id is uuid.
* clients will have to know the specific uuids.
* a topic is a set of bins

bin
---

* a bin is unique to a single client thread.
* id is uuid.
* keyring
* k/v records

keyring
--------

secret key for bin is encrypted to all subscribers' public keys

k/v store
----------

* records are {key, value}.
* key is {binId, counter}.
* counter is client issued because it's local and updates could be frequent.
* values are records encrypted with bin secret key.

user
----

**user** is an entity authorized to to have a role in the system. This does not include the storage service, which sees only userIds, not public keys.

* id is uuid.
* public key (known to other users).
* private key.

API
===

```
# Only returns 
getTopicBins([ {topicId}, ... ]) -> 
  [ {topicId, binId, lastBinCounter}, ... ]

getBinKey(binId, userId) -> {encrypted bin key}

getBinRecs(binId, lastCounter) -> [ {rec}, ... ]

putBin(binId, topicId, keyring) -> 200 Success

# Keep trying to post on failure, this is idempotent.
# However, all records must be in order, and client
# can't skip a counter number.
putBinRecs(binId, [ {rec}, ... ]) -> 200 Success

addBinKeys([ {binId, [ {userId, encrypted key}, ... ]}, ... ]) ->
  200 Success
```

Client Operations
=================

Retrieve latest records
-----------------------

*This works for booting up for the first time, too.*

```
getTopicBins([ {topicId}, ... ]) -> binHeaders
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


  
