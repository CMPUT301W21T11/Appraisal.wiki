# Hierarchy 

<img align="center" src="https://firebase.google.com/docs/firestore/images/structure-data.png" width="500">

Documents live in collections, data lives in documents, **collections can also live in documents**

Collection: Users

Documents: user_001

Data: `first : "Ada" last : "Lovelace" born : 1815`

[Data Model](https://firebase.google.com/docs/firestore/data-model)
[Data Types](https://firebase.google.com/docs/firestore/manage-data/data-types)
[Data Structure](https://firebase.google.com/docs/firestore/manage-data/structure-data)

# Experiments Collection
## Structure
  * Exp_ID (Document) `subscriptions(int), minTrials(int), owner(string), type(string), desc(string), isEnded(boolean), isGeoRequired(boolean)`
    * **Experimenters (Collection)**
       * ExperimenterID (Document) `countTrials(int), isIgnored(boolean)`
         * **Trial (Collection)**
           * Trial_ID (Document) `date(int), geolocation(geopoint | string)`

## Usage
  * exp_001 `500, 3, John, Binomial, Pass or Fail, False`
    * **Experimenters**
       * user_001 `20, False`
         * **Trial**
           * trial_001 `date(date and time), geolocation(geopoint | string)`

# Users (Collection)
# Forums (Collection)