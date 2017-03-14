This page contains a proposed roadmap for the ``aleph`` software package. It is inspired by the use cases of OCCRP (Organized Crime and Corruption Reporting Project), the principal contributor to the package at the time of writing. Of course, we're glad to accept pull requests for functionality contributed by others that does not fall within the scope of this roadmap.

## Milestones

The following milestones form a rough-grained product development roadmap for ``aleph``. Items marked with [DNI] are requirements of OCCRP's Google [Digital News Initiative](https://www.digitalnewsinitiative.com/fund/) grant.

### 2017Q1 - Stabilising the code base

* In this milestone, our focus will be to remove technical debt by simplifying the way in which ``aleph`` is deployed, by modularising the code base (in particular by extracting the document ingestion code) and by enabling native user logins and registration. [GitHub milestone...](https://github.com/pudo/aleph/milestone/1)

### 2017Q2 - Revamping the user interface

* We will study, structure and formalise user needs to have a shared understanding of the goal of this package. This will include an in-person user research effort, and a workshop with technology experts in San Francisco.
* Our current user interface is based on Angular 1.x, which has been discontinued. We will choose and implement a new JavaScript front-end toolkit and begin to re-implement the front-end using the new framework. This work will be inspired by (if somewhat parallel to) to the user research and design work also conducted.

### 2017Q3

* We need to begin early iterations on the notion of an [[Investigation Workbench]], based on the current collections feature. This should include the ability to easily and quickly create entity profiles and receive additional journalistic leads based on structured data in the system.
* [DNI] Improvements to the data infrastructure should include iteration on the bulk entity loading feature, the crawler system and the entity/feature extraction from documents.
* [DNI] A better notifications subsystem should inform reporters not just about new documents matching their search terms, but also about bulk entity data that is relevant to them. It should be easier to manage and subscribe to a watch list, i.e. track bulk searches.

### 2017Q4

* [DNI] At this point, the [[Investigation Workbench]] should have matured and provide an easy way for reporters to structure their investigative context (companies, people, documents, notes).
* [DNI] The [[Investigation Workbench]] should generate [useful recommendations for further paths of inquiry](https://github.com/pudo/aleph/wiki/Lead-Generation), including leads from documents, bulk entity databases. Users should be allowed to easily check and discard these leads.
* [DNI] The [[Investigation Workbench]] should generate per-investigation graphs that can be integrated from multiple sources. 
* Consider including external data enrichment from remote databases.

### 2018Q1

* [DNI] Begin implementing visual data exploration tools for the [[Investigation Workbench]], including network diagrams, time lines and (possibly) map-based visualisations. 
* [DNI] Make sure the investigative workbench enables collaboration between reporters.

### 2018Q2

* [DNI] Mature the [[Investigation Workbench]], visual data representations and [[Lead Generation]] technology.

### 2018Q3

* [DNI] Document the solution and support replication in non-OCCRP environments. 