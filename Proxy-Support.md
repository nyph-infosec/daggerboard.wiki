Daggerboard makes external connections to the NIST National Vulnerability Database (NVD) to analyze SBOMs. If your environment requires the use of a proxy for external connections, use the .env file to set the proxy configuration.

```
1. Edit the file /var/www/Daggerboard/daggerboardproject/.env
2. Add proxy server to the PROXY= variable

Ex: PROXY=https://proxy.example.com:8080
```