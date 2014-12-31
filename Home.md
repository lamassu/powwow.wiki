Structure
=======

topic
-----

* id is uuid
* clients will have to know the specific uuids
* [ bin, ... ]

bin
---

* id is uuid
* keyring
* k/v records

keyring
--------

secret key for bin is encrypted to all subscribers' public keys

k/v store
----------

* records are {id, rec}
* ids are uuids (probably better than hashes of content here)
* values are records encrypted with bin secret key

API
===

```
getTopicBins([ topicId, ... ]) -> [ {topicId, binId, recordCount}, ... ]
getBinCount(binId) -> count
getBinKeys(binId) -> [ {key}, ... ]
getBin(binId) -> { {keyring}, [ {rec}, ... ] }
getBinRecs(binId, [ {key}, ... ]) -> [ {rec}, ... ]
```

Client Operations
=================

Just got online, sync everything up
-----------------------------------

```
for each topicKey:
  getTopicBins(topicKeys) -> binHeaders
  for each binHeader in binHeaders:
    if binHeader.count > cachedBinCount(binHeader.id):
      getBinIds(binHeader.id) -> binIds
        uncachedBins(binIds) -> requestedBinIds
        getBinRecs(requestedBinIds) -> binRecs
          cache(binRecs)
```

