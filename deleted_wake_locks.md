# deleted_wake_locks

**Author(s):** sven, credits to Tritonio_GR @xda-dev

**Ranking:** n/a

**Speaking Name:** deleted_wake_locks

**Rationale:**
In the API available to android drivers it is advised to call wake_lock_destroy before freeing the memory of the wakelock struct that you created. This is probably done on shutdown OR perhaps if for some reason a driver is unloaded from the kernel. Whenever it does this it ads the wakelock stats to the deleted_wake_locks.

**Know actions:**
AlarmManager itself is not generating partial wakelocks but the applications (intents) that were set to be called when an alarm goes off do.
Alarms can be listed through the menu "Actions - Alarms".

**Known conditions of occurence:**  
In relation to Wifi and depending on the sleep policy wakelocks seem to be collected when screen goes off and Wifi is turned off

**Related wakelocks:** 

**References:** 
http://forum.xda-developers.com/showpost.php?p=27227201&postcount=5644
http://www.netmite.com/android/mydroid/cupcake/kernel/kernel/power/wakelock.c
http://elinux.org/Android_Power_Management