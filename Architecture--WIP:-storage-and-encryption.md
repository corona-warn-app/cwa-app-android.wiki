


## Android implemantion
Cover iOS special aspects
- used Frameworks
- major used libaries
- used implementation patterns


# Storage and Encryption

## Database 
The [Room Persistence Library](https://developer.android.com/topic/libraries/architecture/room) is used to store Exposure Summaries retrieved from the Exposure Notification API. These are used to calculate risks levels in accordance to specifications provided by the Robert Koch-Institut.

[SQLCipher](https://www.zetetic.net/sqlcipher/) is used to encrypt the database.

# Shared preferences 

[SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences) is used to store the following data:
* application settings
* last calculated risk levels
* time data for tracing
* time data to time background jobs
* time data for calculation of server fetch

For encryption, the [EncryptedSharedPreferences](https://developer.android.com/reference/androidx/security/crypto/EncryptedSharedPreferences) implementation of SharedPreference is used.


# Transactions

The transactions are implemented with 

## Retrieval of Diagnosis Keys


