#GTALK_ASYNC_CONN_com.google.android.gsf.gtalkservice.AndroidEndpoint

**Author(s):** credits to lmihaila @xda-dev

**Ranking:** n/a

**Speaking Name:** AndroidEndpoint

**Rationale:**
This wakelock has been found to occur under certain non reproducible conditions, showing high wakelock counts and in certain cases high wake times. As the reasons are not exactly known there is no garanty that this wakelock does not occur for other yet unknown reasons.

**Know actions:**
In one case (see ref) this wakelock was successfully removed by changing the proxy / re-creating an APN definition and leaving the proxy blank for that APN. The "faulty" proxy was predefined for the provider Orange but it is not excluded that proxies from other providers show the same effect.

**Known conditions of occurence:**  
Conditions are unclear, to be confirmed

**Related wakelocks:** 
Other GTALK_ASYNC_CONN partial wakelocks

**References:** 
http://forum.xda-developers.com/showpost.php?p=22786143&postcount=3416
