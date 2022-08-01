### Getting Started
The superuser is automatically configured for your environment:

```
Username: admin
Password: daggerboard
```

Please change the password in the DaggerBoard Admin panel.

---
### Uploading SBOMs

1. User Uploads SPDX or CycloneDX SBOM.
2. The SBOM is parsed and correlation is performed against the **local data object** for CPE.
   * If a match is found:
      *	Get the CVSS score.
      * Scrape ExploitDB based on the CVE for any exploits that exist. [https://www.exploit-db.com/]
      * Daggerboard database is populated.
      * User is prompted on successful upload.
   * If not matched:
      * A detailed search is performed on NVD website to match the CPE to the version.
      * If the detailed search finds a match:
         * Scrape ExploitDB based on the CVE for any exploits that exist. [https://www.exploit-db.com/]
         * Daggerboard database is populated.
         * User is prompted on successful upload.
      * If the detailed search does not find a match:
         * A “Not Found” comment is generated.
         * Populate the Daggerboard database.
         * User is prompted on successful upload.

---
### Implementing LDAP Authentication 

Daggerboard supports the option to implement LDAP by adding your LDAP configuration within the daggerboard admin panel. Under _authentication and authorization_ you will need to provide the following values that are related to your LDAP environment:


```
SERVER URI	         Server URI should begin with ldap:// or ldaps://
BIND DN	                 Location of the authorized account in the LDAP directory tree
BIND PASSWORD	         The password to be used with the BIND DN
USER SEARCH	         Object that will locate a user in the directory.
GROUP SEARCH	         Object that finds all LDAP groups that users might belong to.
AUTH LDAP GROUP TYPE	 Instance describing the type of group returned by GROUP SEARCH.
AUTH LDAP REQUIRE GROUP	 The distinguished name of a group; authentication will fail for any user that does not belong to this group.
``` 

