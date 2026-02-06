## About
A Learning Record Store (LRS) is a persistent store for xAPI statements and associated attachments and documents. The full LRS specification can be found in Part 3 of the [xAPI specification](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md). SQL LRS is distinct from other LRSs developed at Yet Analytics for being SQL-based and supporting multiple SQL database management systems (DBMSs) like SQLite and Postgres.

## [SQL-LRS](https://github.com/adlnet/ecc-openlxp-xds)

### Features
- A user interface that features API credential management, admin account management, statement browsing and management, and LRS monitoring
- A [Docker image](https://github.com/yetanalytics/lrsql/blob/main/doc/docker.md)
- Custom [Statement authority configuration](https://github.com/yetanalytics/lrsql/blob/main/doc/authority.md)
- Authentication via [OpenID](https://github.com/yetanalytics/lrsql/blob/main/doc/oidc.md)
- Support for BI platforms like [Apache Superset](https://github.com/yetanalytics/lrsql/blob/main/doc/superset.md)
- [Reactions](https://github.com/yetanalytics/lrsql/blob/main/doc/reactions.md)

### How to uae SQL-LRS
SQL LRS admin accounts can be created using the user interface (see [Getting Started](https://github.com/yetanalytics/lrsql/blob/main/doc/startup.md)) or API calls (see [Endpoints](https://github.com/yetanalytics/lrsql/blob/main/doc/endpoints.md)). Accounts can be used to create or access SQL LRS credentials. These credentials, which consist of an API key, a secret API key, and their scopes ([described in the xAPI spec](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#42-oauth-10-authorization-scope)), are then used as headers for LRS-specific methods to authenticate and authorize the request sender.

### Configuration
1. [Getting Started](https://github.com/yetanalytics/lrsql/blob/main/doc/startup.md)
2. [Setting up TLS/HTTPS](https://github.com/yetanalytics/lrsql/blob/main/doc/https.md)
3. [Authority Configuration](https://github.com/yetanalytics/lrsql/blob/main/doc/authority.md)
4. [Docker Image](https://github.com/yetanalytics/lrsql/blob/main/doc/docker.md)
5. [OpenID Connect Support](https://github.com/yetanalytics/lrsql/blob/main/doc/oidc.md)
    - [Auth0 Setup Guide](https://github.com/yetanalytics/lrsql/blob/main/doc/oidc/auth0.md)

