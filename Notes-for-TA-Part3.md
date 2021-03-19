There is a bug related to the trials collection in firebase.
* Each user has their own local counter of Trials, and every time a user adds a trial, it updated their local counter, but not the global counter. The bug is with the firebase listener.

