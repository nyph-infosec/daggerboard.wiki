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

