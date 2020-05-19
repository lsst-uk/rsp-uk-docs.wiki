The following describes a list of known issues that should be expected when accessing the existing version of the LSST:UK LSP Prototype Services:

### Firefly 

* **Default TAP Service not valid**<br/>
When first visiting the Firefly page, we see an error: <br/>
`Error:`
`Failed to get schemas for https://lsst-lsp-stable.ncsa.illinois.edu/api/tap: Retrieval timed out`
<br/> This is most likely due to the Firefly/SUIT docker image, which defaults to an invalid version of the LSST TAP service.

* **TAP Service without "/" at the end doesn't work** <br/>
i.e. http://tap.roe.ac.uk/osa doesn't work but http://tap.roe.ac.uk/osa/ does

* **Single Table Search around object name doesn't work on WFAU TAP Services** <br/>
Reason is that the query that is generated contains ADQL Geometry, which we do not support, (e.g.
SELECT * FROM ATLASDR1.atlasSource WHERE CONTAINS(POINT('ICRS', ra, dec),CIRCLE('ICRS', 148.88822109, 69.0652947, 0.002777777777777778))=1)
SELECT * FROM ATLASDR1.atlasSource WHERE CONTAINS(POINT('ICRS', ra, dec),CIRCLE('ICRS', 148.88822109, 69.0652947, 0.002777777777777778))=1

### Nublado (JupyterHub)
* **Example Notebooks don't work**<br/>
