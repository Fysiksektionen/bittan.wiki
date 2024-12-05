## Certificates
You have to (using your webserver of choice, e.g nginx) check the client certificates of all requests going to ``<base_url>/swish/callback``.
Unverified requests must not reach this endpoint since requests that reach the django application are assumed to be verified and are not checked in the django app. 