The following describes a list of known issues that we've found when deploying the current version of the Rubin Science Platform Prototype Services:

### RSP Installer
* **Installer produces an exception:** <br/>
The installer produces an exception at the line: GIT_BRANCH=${GITHUB_HEAD_REF:-git branch --show-current}
The cause seems to be that the "--show-current" parameter is not known in the version of the client we are using.
 

### Firefly 

* **Default TAP Service not working**<br/>
When first visiting the Firefly page, we see an error: <br/>
`Error:`
`Failed to get schemas for https://rspdev.ddns.net/api/tap: IO problem` <br/>
Exception in Firefly logs: <br/>
`javax.net.ssl.SSLHandshakeException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target`

* **"nul null" where username would be expected to appear**<br/>

* **logout button takes us to a 404 page (http://hostname/oauth2/sign_in)**<br/>

* **TAP Service without "/" at the end doesn't work** <br/>
i.e. http://tap.roe.ac.uk/osa doesn't work but http://tap.roe.ac.uk/osa/ does


* **Single Table Search around object name doesn't work on WFAU TAP Services** <br/>
Reason is that the query that is generated contains ADQL Geometry, which we do not support, e.g.
`SELECT * FROM ATLASDR1.atlasSource WHERE CONTAINS(POINT('ICRS', ra, dec),CIRCLE('ICRS', 148.88822109, 69.0652947, 0.002777777777777778))=1)`


### Nublado (JupyterHub)
* **Following Notebooks don't work**<br/>
* * **wise_color_color.ipynb** <br/>
SSLError: HTTPSConnectionPool(host='rspdev.ddns.net', port=443): Max retries exceeded with url: /auth/analyze (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self signed certificate (_ssl.c:1124)')))
* * **token-info.ipynb** <br/>
SSLError: HTTPSConnectionPool(host='rspdev.ddns.net', port=443): Max retries exceeded with url: /auth/analyze (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self signed certificate (_ssl.c:1124)')))
* * **LSST Catalog Access Tutorial.ipynb** <br/>
SSLError: HTTPSConnectionPool(host='rspdev.ddns.net', port=443): Max retries exceeded with url: /auth/analyze (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self signed certificate (_ssl.c:1124)')))
* * **Firefly.ipynb** <br/>
OSError: [Errno 30] Read-only file system: '/datasets/hsc' <br/>
NameError: name 'afw_display' is not defined<br/>
NameError: name 'fc' is not defined<br/>
