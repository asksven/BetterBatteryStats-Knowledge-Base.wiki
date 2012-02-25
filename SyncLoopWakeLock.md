Author(s): sven

Ranking: n/a

Speaking Name: SyncLoopWakeLock (Account Sync)

**Rationale:**
 SyncLoopWakeLock is the wakelock used by the Android SyncManager (android.content.SyncManager) and was introduced starting in 4.01. The sync service is responsible for syncing all the accounts from "Settings" - "accounts and sync". A wakelock is held while the sync process is running.

The more items are getting synced and the more often the sync occurs the higher the wakelock time will be.

Potentially the wakelock time is prone to raise in case of bad data connectivity.

Examples of accounts are: twitter, google+, linkedin, google mail

**Know actions:**
Actions to reduce wakelocks:

* Remove any unwanted accounts
* Check the settings and remove any unwated options (contact sync)
* Check the frequency of the sync and see if you really need it as defined  

**Known conditions of occurence:** 
This wakelock is held by the SyncManager while handling sync actions (method handle()). Previously this wakelock was known as *sync*. Under bad data connectivity conditions, with poorly designed Sync providers this wakelock is held longer.


Related wakelocks: *sync*

References:
https://github.com/asksven/BetterBatteryStats-Knowledge-Base/wiki/sync

Sources:
New implementation: http://grepcode.com/file/repository.grepcode.com/java/ext/com.google.android/android/4.0.3_r1/android/content/SyncManager.java#SyncManager
Old implementation (*sync*): http://grepcode.com/file/repository.grepcode.com/java/ext/com.google.android/android/2.3.7_r1/android/content/SyncManager.java#SyncManager.0SYNC_WAKE_LOCK