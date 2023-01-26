## Supported SPDX Formats
Daggerboard supports the following SPDX formats:
* CycloneDX
* RDF
* Tag/Value

JSON SPDX files are not supported, but this is currently under analysis. Samples of the various SPDX formats can be found here (under "Producing/Consuming SPDX Documents"): https://spdx.dev/resources/use/. 

An example of generating tag/value SPDX with Syft:\
`syft %repo_name or directory% -o spdx_tag_value >> new_tagvalue_sbom.spdx`

## Troubleshooting SBOM Upload Errors
To troubleshoot an SBOM upload error, the upload log file can be reviewed at /var/www/sbomscripts/sbom.log.

### Common Errors
* _2022-05-24 11:39:01 ERR-4-sbomhash: Removing testfile.spdx. Corrupt file._ - indicates that an unsupported SPDX format has been uploaded or a tag is missing. 
* _2022-06-08 11:06:01 ERR-2-sbomhash: File testfile.spdx with SHA1 hash sbomhash has been already processed._ - indicates that a duplicate SBOM has been uploaded. 