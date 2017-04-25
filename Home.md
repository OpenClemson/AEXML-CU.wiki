### Purpose of this fork:

AEXML did not retain whitespace outside of element values so original document structure was lost. XML signatures used in [ECP](https://wiki.shibboleth.net/confluence/display/CONCEPT/ECP) SOAP payloads have to keep this structure, otherwise the process will fail.