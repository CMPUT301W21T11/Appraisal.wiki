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
  * Exp_ID (Document) `subscriptions(int), minTrials(int), owner(str), type(str), desc(str), region(str), isEnded(bool), isGeoRequired(bool)`
    * **Experimenters (Collection)**
       * ExperimenterID (Document) `countTrials(int), isIgnored(bool)`
         * **Trial (Collection)**
           * Trial_ID (Document) `date(date and time), geolocation(geopoint | str)`

## Usage
  * exp_001 `500, 3, John, Binomial, Pass or Fail, False`
    * **Experimenters**
       * user_001 `20, False`
         * **Trial**
           * trial_001 `2016-09-20 09:34:00, 53.52667785793429, -113.52644318267107 | Edmonton`

# Users (Collection)
## Structure
   * UserID [email(string), phone# (int)]
     * **Subscriptions
        * ExpID
	  * **MyExperiments (owned by user)
	      * ExpID

# Forums (Collection)