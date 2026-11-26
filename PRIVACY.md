# Typesense on TOS privacy policy

This policy covers the self-hosted TOS package for Typesense. The NAS administrator operates the installation and controls its data and backups.

## Data and purpose

Typesense receives and indexes documents and serves query results. It stores collections, index data and the generated administrator key in the TOS data directory under `/data/typesense`.

## Sharing and external services

Documents and query results flow between Typesense and the clients authorized by its API keys. If the operator enables external embedding or other remote integrations, the selected provider can receive document or query content and credentials as required for that integration.

Installation and updates can contact TOS distribution services and container registries to obtain packages and images. Requests to external services are handled according to the services and locations selected by the operator.

## Retention, access, correction and deletion

Documents persist until changed or deleted under the operator's collection settings. Authorized clients can retrieve, update and delete documents or collections through the API. The administrator sets backup retention and removes corresponding copies where appropriate.

To remove an entire instance, stop it and identify the app-owned storage in Docker Manager before deleting it. The NAS administrator should handle retained backups separately and verify the effects of the TOS uninstall options. Contact the NAS administrator to request access, correction or deletion of data held by the instance.

## Security and support

Use scoped API keys for clients and restrict their access to the network port. Protect the administrator key and the data directory and use TLS across trust boundaries.

For questions about the TOS package, use the repository's issue tracker. Omit private data, credentials and unredacted logs from public reports.
