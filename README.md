Welcome to EDLM Portal!

EDLM Portal is an enterprise learner platform that uses a Micro-Services design to enable learners to search and discover courses and competencies, curate personal learning collections, and build structured learning plans. It also supports learning applications that align to a user’s military status and role-based pathways.

# About
EDLM Portal works as a coordinated set of services:
* [EDLM-PORTAL](Enterprise-Digital-Learning-Management-Portal-(EDLM-PORTAL)) - provides the learner-facing interface for course discovery, learning plan creation, course collection management, progress tracking, and application submission.
* [EDLM-PORTAL-BACKEND](Enterprise-Digital-Learning-Management-Portal-Backend-(EDLM-PORTAL-BACKEND)) - powers the Portal UI with REST APIs for learning plans and learner applications. Integrates xAPI/LRS for course progress tracking and synchronizes learner goals with ELRR Services.
* [ELRR-SERVICES](Enterprise-Learner-Record-Repository-Services-(ELRR)) - serves as the record system for learner goals, which includes competencies, and learning resources (courses).
* [XDS](Experience-Discovery-Service-(XDS)) - provides discovery of experiences/courses for end users.
* [CASS](Competency-and-Skills-Service-(CASS)) - provides competency frameworks

## EDLM Portal System Architecture
```mermaids
---
title: EDLM Portal Connected Systems
---
graph TD;
        subgraph Legend
                S1("System")-->|Connected|S2("System");
                S1-.->|Future Planned|S2;
        end
        
        subgraph "EDLM Portal"
                UI[EDLM Portal UI];
        end
        
        subgraph "Backend Services"
                PB[Portal Backend];
                XDS[XDS Backend];
                ECCR[ECCR/CASS];
        end
        
        subgraph "External Services"
                ELRR[ELRR Services];
        end
        
        UI-->|API Calls|PB;
        UI-->|API Calls|XDS;
        UI-->|API Calls|ECCR;
        PB-->|Data Services|ELRR;
```
Together, these services provide:
* **Discovery and catalog access** from connected content sources.
* **Learning plan management** with goals, competencies, and course selections.
* **Course collections(interest lists) management** for organizing and saving courses for future reference.
* **Learner applications** with supporting experience and course evidence.
* **Progress tracking** through xAPI/LRS integrations for course status.
* **Administrative and configuration controls** for permissions and connected systems.
