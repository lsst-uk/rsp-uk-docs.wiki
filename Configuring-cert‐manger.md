cert-manager automates the process of creating and renewing TLS certificates. The Phalanx documentation for configuring cert-manager is [here](https://phalanx.lsst.io/applications/cert-manager/index.html). For our configuration one minor change is required since we are using AWS Route53 to host only the `tls` subdomains and not `lsst.ac.uk` itself.

Configuration checklist:
We'll assume that the RSP being deployed is going to be hosted at `myrsp.lsst.ac.uk`

1. Create a new hosted zone named `tls.myrsp.lsst.ac.uk` in Route 53. Make a note of its zone ID.
2. Add an NS glue record for `tls.myrsp.lsst.ac.uk` to the `lsst.ac.uk` zone in DDI. (This is slightly different to the Phalanx documentation.)