## About 
The open-source Competency and Skills System (CaSS) is designed to serve as a competency management resource for the DoD. It provides an infrastructure enabling competencies, competency frameworks, and competency-based learner models to be managed and accessed independent of any given learning management system, course, training program, or credential.

## Role in EDLM

The Competency and Skills Service (CASS) provides competency framework data to the EDLM Portal system. The [EDLM Portal UI](Enterprise-Digital-Learning-Management-Portal-UI(EDLM-PORTAL-UI)) connects directly to CASS using client-side environment variables(NEXT_PUBLIC_ECCR_API, NEXT_PUBLIC_ECCR_DOTE_UUID, NEXT_PUBLIC_ECCR_TYPE) to retrieve and display competency details. The [EDLM Portal Backend](Enterprise-Digital-Learning-Management-Portal-Backend-(EDLM-PORTAL-BACKEND)) also connects to CASS via the Target ECCR API defined in its Configuration object to search for competencies to validate ECCR references when learners add competencies to their learning plans.

The current integration is a specific solution for one client use case. The data retrieved from CASS is used to create a competency search that pairs with our course search, tag courses with appropriate competencies, and attach learning plans with competency proficiencies to work towards. The API calls used to generate the competency search in the EDLM portal were targeted to hit one specific framework. The original call to the framework does not return data in a digestible format, it returns some of the information needed and links to the individual competencies that are stored on the CASS site. So, to retrieve the rest of the data about the competencies within the framework a cascading loop of API calls was developed to continue to build the dataset until finished. This code was a temporary and specific solution to solve for clients needs at the time and show the possibilities of a global competency search. The CASS site would sometimes go down for temporary reasons, so a file was created to store a version of the framework in a json format to prevent the portal from failing if CASS was down.

The future state goal for the portal is to have a real competency search integrated with a different software system that holds the same competency and skill information but efficient api calls. This system was in progress but did not reach the stage for integration with the EDLM Portal yet. The new system was intended to replace CASS but store the same type of data.  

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

Finally, the port designated in "PORT" needs to be opened up
