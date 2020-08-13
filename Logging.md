Logging is implemented within the framework using the SLF4J API. The framework components provide a couple of types of logging that can be turned on for diagnostic purposes:

* _Message trace_ - this records the passage of a message through the framework components from entry point to exit point, using the message ID from the metadata of the message wherever possible to allow separate log lines to be related. Output is at `TRACE` level.
* _JSON schema validation errors_ - these are logged at `DEBUG` level when an incoming message fails to validate against the relevant JSON schema.

Framework logging can be controlled by changing the logging level of the `uk.gov.justice.services` category.
