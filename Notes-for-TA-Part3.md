* Upon running the app, an ~2 second delay is needed before "Being" button is clicked to wait for the firebase listeners to capture the user id.
* If you the app cannot authenticate you, and it keeps crashing on the "Begin" button, follow these steps:
    * On the emulator go to settings>Apps & notifications>Appraisal>Storage & cache>clear storage
    * Then run the app again, and wait until it authenticates you and prints your new User ID in the Log, then press "Begin"