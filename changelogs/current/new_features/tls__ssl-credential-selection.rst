Added the runtime guard ``envoy.reloadable_features.tls_use_ssl_credential``, default ``false``.
When set to ``true``, a listener offers the :ref:`certificates <arch_overview_ssl_cert_select>` that
could serve a connection to BoringSSL as ``SSL_CREDENTIAL`` objects, in
Envoy's order of preference, and BoringSSL serves the first one that the client supports. This
applies to certificates without their own ``tls_params``, OCSP staple or must-staple setting, in a
context without a custom ``SSL_CTX`` callback. A private key provider, ``signature_algorithms`` or a
compliance policy of the context are applied to each credential, and a ``CERTIFICATE PROPERTIES`` PEM
block before the leaf certificate (as in ACME ``application/pem-certificate-chain-with-properties``)
is passed as the certificate properties of the credential, for trust anchor identifier matching.
Other certificates keep Envoy's own selection. QUIC listeners are unchanged.
