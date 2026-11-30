# FHIR Bulk Data Access Implementation Guide

The FHIR Bulk Data Access Implementation Guide defines a standardized, FHIR based approach for exporting bulk data from a FHIR server to a pre-authorized client.

### View

* Official Publication: https://hl7.org/fhir/uv/bulkdata/
* CI Build: https://build.fhir.org/ig/HL7/bulk-data/

### Build

To build this Implementation Guide, please see the [IG Publisher documentation](https://confluence.hl7.org/pages/viewpage.action?pageId=175618322)

Build scripts (`_genonce.sh`, `_updatePublisher.sh`, etc.) are not kept in this repository, because the IG Publisher flags scripts in an IG's root folder as a security risk. Download `publisher.jar` from the [IG Publisher releases](https://github.com/HL7/fhir-ig-publisher/releases/latest) into `input-cache/`, then run:

```
java -jar input-cache/publisher.jar -ig .
```

Or, with Docker:

```
docker run --rm -v "$(pwd)":/home/publisher/ig -w /home/publisher/ig hl7fhir/ig-publisher-base:latest java -jar input-cache/publisher.jar -ig .
```

### Contribute

If you have suggestions or need to discuss potential substantive changes, please:
* Join the conversation in [`#bulk-data` on chat.fhir.org](https://chat.fhir.org/#narrow/stream/179250-bulk-data)
* Submit change requests or issues through the [HL7 JIRA](https://jira.hl7.org/)

