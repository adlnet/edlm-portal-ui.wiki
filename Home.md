Welcome to the Enterprise Digital Learning Management (EDLM) Portal wiki! This portal serves as a place for centralized learning management through a user interface and multiple backend components. 

EDLM Portal uses a Micro-Services design to enable learners to search and discover courses and competencies, curate personal learning collections, and build structured learning plans. It also supports learning applications that align to a user’s military status and role-based pathways.

# About
EDLM Portal works as a coordinated set of services:
* [EDLM-PORTAL](Enterprise-Digital-Learning-Management-Portal-UI(EDLM-PORTAL-UI)) - provides the learner-facing interface for course discovery, learning plan creation, course collection management, progress tracking, and application submission. It connects to the Portal Backend and XDS Backend applications.
* [EDLM-PORTAL-BACKEND](Enterprise-Digital-Learning-Management-Portal-Backend-(EDLM-PORTAL-BACKEND)) - provides the Portal UI with REST APIs for learning plans and learner applications. Integrates xAPI/LRS for course progress tracking and synchronizes learner goals with ELRR Services.
* [ELRR-SERVICES](Enterprise-Learner-Record-Repository-Services-(ELRR)) - serves as the record system for learner goals, which includes competencies, and learning resources (courses).
* [XDS](Experience-Discovery-Service-(XDS)) - provides discovery of experiences/courses for end users that connects the portal to additional backend applications.
* [CASS](Competency-and-Skills-Service-(CASS)) - provides competency frameworks.
* [SQL-LRS](SQL-Learning-Record-Store(SQL-LRS)) - provides a persistent store for xAPI statements and associated attachments and documents.

Users can search for courses and competencies, create course collections, and create individual learning plans. This wiki explains how each backend component is used and where the different types of data are stored.    

## EDLM Portal System Architecture

```mermaid
---
title: EDLM Portal Connected Systems
---
graph TD;
        subgraph Legend
                1("System")-->|MVP|2("System");
                1("System")-.->|Future Planned|2("System");
        end
        subgraph External Applications
                XDS;
                ELRR[ELRR Services];
                Moodle;
                CASS;
                LRS[SQL LRS];
        end
        subgraph EDLM Portal
                BE[EDLM Portal Backend];
                UI[EDLM Portal UI];
        end
        XDS-->|Courses|BE & UI;
        ELRR-->|Goals|BE;
        LRS-->|Activities|BE;
        Moodle-->|Course Status|UI;
        CASS-->|Competency & Credential|UI & BE;
        BE-->UI;
```

Together, these services provide:
* **Discovery and catalog access** from connected content sources.
* **Learning plan management** with goals, competencies, and course selections.
* **Course collections(interest lists) management** for organizing and saving courses for future reference.
* **Progress tracking** through xAPI/LRS integrations for course status.
* **Administrative and configuration controls** for permissions and connected systems.

## EDLM Portal UI

The EDLM Portal UI is a Next.js-based web application built with React and Tailwind CSS. The goal of this application is to bring together the functionality of different backend applications and give users a one-stop shop for learning management. 

The code is currently written to log users in using an authentication token from Platform One. For local development, users can run the portal backend and log in to simulate a logged-in user on the portal. Once a user is logged in, their name will appear in the top right of the page and their role will be determined.  

The portal is equipped to handle two different roles: a leader and a learner. Currently, the only major feature separating these two roles is whether the users sees the "My Learning Summary" tab or the "Leader's Report" tab. These tabs are mostly hard-coded with sample data, but with more development time, the goal would be to expand these tabs to be live data as well as add some more leader specific functionality. The role of the user is determined by the "manager" flag located in the portal backend. A user has manager set to true when they are added into a group present in the "Manager Group" list under a configuration object. 

The "My Applications" section of the EDLM portal was originally developed based on requirements from the Sexual Assault Prevention and Response Office (SAPRO). The complete functionality was never finished, so this portion of the application does not function properly. The basic APIs exist of CRUD exist in the backend and the front-end does create applications but once the process passes the code of ethics, it no longer makes any backend calls.

The portal tracks user learning activities using the Experience API (xAPI). It sends xAPI statements to the EDLM Portal Backend, which stores them in SQL-LRS. Currently, tracked activities include searches (`searched`), saved searches (`saved`), curated lists (`curated`), shared collections (`shared`), and explored courses (`explored`). The Portal UI also gets course completion, in-progress, and enrolled status data from SQL-LRS through the Portal Backend.

All of the talent manager files located in the repository were a separate portal that was partially developed. None of these files are used in the EDLM Portal but they were never taken out of the repository due to the possibility of requirements changing to create that portal again. 

## EDLM Portal Backend

The EDLM Portal Backend holds both user data created by the user while using the portal as well as important configuration objects. There are three configuration objects that someone with admin access or a developer needs to create in order for the portal to function. 

The first configuration object, named simply "Configuration" holds the following variables:

* Target XDS API
* Target ELRR API
* Target ELRR API Key
* Target ECCR API 
* Manager Group(s)
* Target XMS API
* Target LDSS API
* Org Admin Group(s)
* LRS Endpoint 
* LRS Username
* LRS Password
* LRS Platform 

The "Configuration" object is vital as it determines where each API call to the specified system needs to be routed in order to work. There can only be one configuration object in the system. It also holds which group or groups are managers. The manager groups establish the user roles as explained above.  

The next configuration object is the "Admin Configurations", this object is not limited to a singular instance. The full purpose of this configuration was never developed, but the ability exists in the backend. The goal was to add extra systems (i.e. an XIS) to a specific user or group and have the UI display a link to this system on the side navigation menu. The UI does not access this endpoint or make any API calls but it would exist to give the users who need it a quick way to access the system so it can be configured or adjusted as needed. The admin configurations also allow for the management of object level permissions on a user or group basis. 

The final configuration object is the "UI Configuration". There can be only one UI Configuration and it is used to customize the portal title, logo, and welcome message. It holds two text variables and an image. Once an admin creates a configuration object the changes will reflect in the portal. Admins have the ability to edit the object once it is created if they wanted to make any changes such as a new logo or welcome message. The original idea was to be able to expand this in the future and include items such as extra navigation tab items, custom home page elements, etc.  

## CASS

The current integration with the competency and skills service application is a hyper specific solution for one client use case. The data retrieved from CASS is used to create a competency search that pairs with our course search, tag courses with appropriate competencies, and attach learning plans with competency proficiencies to work towards. The API calls used to generate the competency search in the EDLM portal were targeted to hit one specific framework. The original call to the framework does not return data in a digestible format, it returns some of the information needed and links to the individual competencies that are stored on the CASS site. So, to retrieve the rest of the data about the competencies within the framework a cascading loop of API calls was developed to continue to build the dataset until finished. This code was a temporary and specific solution to solve for clients needs at the time and show the possibilities of a global competency search. The CASS site would sometimes go down for temporary reasons, so a file was created to store a version of the framework in a json format to prevent the portal from failing if CASS was down.  

The future state goal for the portal is to have a real competency search integrated with a different software system that holds the same competency and skill information but efficient api calls. This system was in progress but did not reach the stage for integration with the EDLM Portal yet. The new system was intended to replace CASS but store the same type of data.  

## Authentication

Previously, the EDLM portal used Platform One (P1) authentication, where the UI redirected users to P1's SSO login page and the backend validated the returned JWT via the p1_auth package. Now, with P1 removed, the portal uses Django session authentication for users, eliminating the SSO redirect. CORS and CSRF settings are still set by environment variables, but user accounts will be created manually or through the admin rather than being auto created/updated from a JWT.

To log in to the EDLM portal locally, the user must first log in through the Django admin backend, which creates a session cookie in the browser. Once logged in through the admin, navigating to the frontend UI will automatically recognize the active session, so the user does not need to log in from the UI a second time.
