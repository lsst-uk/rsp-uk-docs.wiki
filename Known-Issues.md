The following describes a list of known issues that should be expected when accessing the existing version of the LSST:UK LSP Prototype Services:

### Firefly 

* **Default TAP Service not valid**<br/>
When first visiting the Firefly page, we see an error: <br/>
`Error:`
`Failed to get schemas for https://lsst-lsp-stable.ncsa.illinois.edu/api/tap: Retrieval timed out`
<br/> This is most likely due to the Firefly/SUIT docker image, which defaults to an invalid version of the LSST TAP service.

### Nublado (JupyterHub)
* **Example Notebooks don't work**<br/>
