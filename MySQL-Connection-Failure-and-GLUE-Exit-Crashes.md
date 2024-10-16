### Description

Users may encounter database connection failures and crashes when starting GLUE with certain versions of MySQL. Specifically, the crash can occur when GLUE is configured to connect to a MySQL database with the ?useSSL=false parameter in the connection URL, and GLUE outputs errors related to "Communications link failure" or "Database connection error."

**Example Error:**

```
Exception in thread "main" uk.ac.gla.cvr.gluetools.core.GluetoolsEngineException: Database connection error: Communications link failure
```

#### Affected Versions:

-   MySQL v5.7 and v8.x
-   GLUE versions 1.1.6 or later

* * * * *

**Possible Cause:** This issue may stem from a bug in the MySQL JDBC driver or a misconfiguration in how SSL is handled during the database connection. MySQL's handling of SSL connections and the `useSSL` flag in the JDBC URL can sometimes cause inconsistent behavior, leading to failed connections and crashes.

* * * * *

### Workaround: Adjust the GLUE Configuration

A workaround that has been reported to resolve this issue involves temporarily removing the `?useSSL=false` parameter from the GLUE database configuration file. However, this results in some additional error output. Follow the steps below:

1.  **Locate the GLUE config file** (typically named `glue-config.xml`).

2.  **Find the `<database>` section**:

```
<database>
    <username>gluetools</username>
    <password>glue12345</password>
    <jdbcUrl>jdbc:mysql://localhost:3306/GLUE_TOOLS?useSSL=false</jdbcUrl>
</database>
```

3.   **Remove `?useSSL=false`** from the `jdbcUrl`:


```
<jdbcUrl>jdbc:mysql://localhost:3306/GLUE_TOOLS</jdbcUrl>
```

**Restart GLUE**.

-   After restarting, GLUE may produce warning messages, particularly about the vendor configuration:

```
WARNING: The 'vendor' config element is deprecated as of GLUE 1.1.6 or later.
```

5.  **Quit GLUE**, restore the `?useSSL=false` parameter in the config file, and restart GLUE. The application should now run without crashing.

* * * * *

### Why This Might Work:

This workaround forces GLUE to bypass some of MySQL's SSL configuration checks, which might be causing the communication link failure. MySQL may default to trying an SSL connection, and the `useSSL=false` parameter could interfere with this process in certain versions of the MySQL JDBC driver.

* * * * *

### Permanent Solution:

Downgrading MySQL to an earlier version (pre-v8) has also been suggested by some users as a potential fix. However, compatibility with your broader system setup should be considered before making such changes.



* * * * *




