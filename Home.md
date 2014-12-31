Structure
=======

topic
-----

* key (name encrypted with account's symmetric key)
* [ bin, ... ]

bin
---

* keyring
* k/v records

keyring
--------

secret key for bin is encrypted to all subscribers' public keys

k/v store
----------

* records are {key, rec}
* keys are uuids (probably better than hashes of content here)
* values are records encrypted with bin secret key

API
===

```
getTopicBins(topic) -> [ {binId, recordCount}, ... ]
getBinCount(binId) -> count
getBinKeys(binId) -> [ {key}, ... ]
getBin(binId) -> { {keyring}, [ {rec}, ... ] }
getBinRecs(binId, [ {key}, ... ]) -> [ {rec}, ... ]
```
