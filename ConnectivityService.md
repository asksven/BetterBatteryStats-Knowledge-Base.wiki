# ConnectivityService

**Author(s):** sven

**Ranking:** n/a

**Speaking Name:** ConnectivityService

**Rationale:**
Service responsible for tracking data connection / apn, establish and maintain connections. This wakelock is held during transition between data connections.

**Know actions:**
May be conditioned by using a different radio/modem or bad coverage, may be reduced by forcing 2G.

**Known conditions of occurence:**  


**Related wakelocks:** 

**References:** 
http://grepcode.com/file/repository.grepcode.com/java/ext/com.google.android/android/4.0.3_r1/com/android/server/ConnectivityService.java#ConnectivityService