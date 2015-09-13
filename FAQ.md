### "Plugin performed restricted action..."
This warning is caused by BungeeCord's security manager which attempts to increase the overall code quality of plugins. Specifically this error occurs due to the way the configuration library processes queries and can be safely ignored (This problem will not be fixed any time soon as this implementation does not affect the server in any way and is most likely saner than anything BungeeCord does internally).

**Example:**
```
17:16:46 [WARNING] Plugin performed restricted action, please inform them to use proper API methods: Illegal thread group access
java.security.AccessControlException: Plugin violation: Illegal thread group access
    at net.md_5.bungee.BungeeSecurityManager.checkRestricted(BungeeSecurityManager.java:39)
    at net.md_5.bungee.BungeeSecurityManager.checkAccess(BungeeSecurityManager.java:62)
    at java.lang.ThreadGroup.checkAccess(Unknown Source)
    at java.lang.ThreadGroup.checkParentAccess(Unknown Source)
    at java.lang.ThreadGroup.<init>(Unknown Source)
    at java.util.concurrent.ForkJoinWorkerThread$InnocuousForkJoinWorkerThread.createThreadGroup(Unknown Source)
    at java.util.concurrent.ForkJoinWorkerThread$InnocuousForkJoinWorkerThread.<clinit>(Unknown Source)
    at java.util.concurrent.ForkJoinPool$InnocuousForkJoinWorkerThreadFactory$1.run(Unknown Source)
    at java.util.concurrent.ForkJoinPool$InnocuousForkJoinWorkerThreadFactory$1.run(Unknown Source)
    ...
```