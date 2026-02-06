## About 
The open-source Competency and Skills System (CaSS) is designed to serve as a competency management resource for the DoD. It provides an infrastructure enabling competencies, competency frameworks, and competency-based learner models to be managed and accessed independent of any given learning management system, course, training program, or credential.

## [CASS](https://github.com/cassproject/CASS)

[High level documentation](https://docs.cassproject.org)  
[Developer documentation](https://devs.cassproject.org)

### Installation
1. Ubuntu/Fedora Linux:
    ```
    wget https://raw.githubusercontent.com/cassproject/CaSS/master/scripts/cassInstall.sh
    chmod +x cassInstall.sh
    sudo ./cassInstall.sh
    ```
    During the installation, you will be asked to select a version to install. Versions are listed at the top of this document.

2. Docker
    Docker images for standalone instances (based on Ubuntu) and distributed/scalable instances (based on Node and Alpine Linux) can be found at:

    https://hub.docker.com/r/cassproject/cass


### Additional requirements
This version of CaSS requires an additional elasticsearch container to run alongside it, along with the following environmental arguments:

- `CASS_LOOPBACK=http://localhost/api/` CaSS's Loopback URL

- `ELASTICSEARCH_ENDPOINT=http://elasticsearch:9200` Where to query Elasticsearch

- `PORT=80` CaSS's open Port

- `CASS_OIDC_ENABLED=true/false` turns on open id login Optional
- `CASS_OIDC_ISSUER_BASE_URL=http://keycloak:8080/auth/realms/realmName/` point at your keycloak realm Optional
- `CASS_OIDC_CLIENT_ID=cass` name of your keycloak client Optional
- `CASS_OIDC_SECRET=secret` secret from your keycloak client Optional
- `CASS_OIDC_BASE_URL=http://localhost/` where to redirect after login Optional

Finally, the port desgignated in "PORT" needs to be opened up
