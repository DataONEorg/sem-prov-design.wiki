Below is introductory information, primarily for this group's graduate students (Sophie and Chase). The informatics papers lay out a larger vision for ecoinformatics-- where the challenges lie, and how they might be resolved, and articulate both technical and sociocultural challenges.  These pieces are intended not just to inform, but to "frame" how we view the issues and their technical resolution. The metadata guides are illustrations of what is in practice now, in the LTER community. The section on Primary Production will probably grow, and could seed a section on authoritative sources for the concepts we will model. The last section "Catalogs", is where one would go to try out terms from the primary production literature, like "woody biomass", 
or "net primary production". These catalogs have considerable overlap (eg. all have LTER metadata).

## PAPERS
### A. Informatics Papers

1) OVERALL ECOINFORMATICS CHALLENGE: Jones et al.describes both the technological and cultural challenges facing ecology in this new era of extremely high bandwidth communication.  It describes the issues with heterogeneous data; the need for metadata (but ultimate inadequacy), the reasons why "semantics" and formal ontologies provide a better solution,  and finally how end-to-end scientific analyses need to be better captured in formal workflows. (DOI: 10.1146/annurev.ecolsys.37.091305.110031) 

2) SOUND DATA PRACTICE: Borer et al.describes in a few simple steps ways to construct your data and analyses to conform to "good practice".  Used by the authors to instruct their graduate students about how to better manage their data, since such skills are rarely properly taught in most graduate program  (DOI: 10.1890/0012-9623-90.2.205).

3) METADATA: Fegraus et al. is a nice description of what constitutes "ecological metadata", as well as the EML format that supports several of the large-scale, international data repositories that we are building.  The EML specification is described in XML, and is the most common metadata spec in DataONE  (DOI: 10.1890/0012-9623(2005)86[158:MTVOED]2.0.CO;2)

4) SEMANTICS:  Madin et al. describes some of our prior work in this area. Figure 1 depicts how we might use ontologies to "bind" or "map" or "semantically annotate" values in data to their corresponding concepts in ontologies.  This paper may be a bit harder to follow, but is an area that we will be exploring from both sides of the equation-- the existing raw data "out there" and what they might contain; and how we use ontologies to link with those raw data to enable scientists to better explore and interpret these. Ultimately, we are trying to advance technologies by linking "formal semantic descriptions of measurements" with environmental data  (doi:10.1016/j.tree.2007.11.007).

5) OPEN SCIENCE: Reichman et al. is another articulation of the need for solutions of the type we're developing within DataONE. Take a look at Figure 1-- basically we will be creating the technology and tools to make that a reality (DOI: 10.1126/science.1197962) 

### B. Metadata guides
1). LTER
* Website area where the LTER info management committee collects its guidelines, all created by committees of LTER site information managers: http://im.lternet.edu/im_practices/metadata/guides
* Best practices for EML metadata:  http://im.lternet.edu/node/910

2) Local (SBC LTER)
* Guide to data table attributes and units in LTER datasets. Generally intended for SBC's occasional assistants handling datasets. Some of this has been incorporated into network-wide guidelines:
http://sbc.lternet.edu/external/InformationManagement/documents/SBC/SBC_Attributes_Units_LTER_data_packages.pdf

### C. Primary Production concepts
1) Introduction to global carbon cycling:   http://earthobservatory.nasa.gov/Features/CarbonCycle/

2) Papers: this list will grow, and may be become a separate page of authoritative sources.
* Chapin, et al (2006) is closely aligned with the measurements used in the LTER. DOI: 10.1007/s10021-005-0105-7


### D. Catalogs
1) DataONE's current web interface for searching data:
*     https://cn.dataone.org/onemercury/ (You also arrive here from http://dataone.org/data)

2) KNB, Knowledge Network for Biocomplexity.    Many of the interfaces being developed for DataONE are based on this one.
*     https://knb.ecoinformatics.org
    clicking "Data" redirects to: https://knb.ecoinformatics.org/#data/page/0

3) LTER catalogs. Generally, the old catalog contains only metadata and pointers to data are ad hoc with the choice to include them left up to the contributor. The new catalog also holds data (not just metadata) and is planned to be our dataone member node.
    
1.     http://metacat.lternet.edu  -- catalog being phased out (="old")
2.     http://portal.lternet.edu -- replacement ("new")

### E. Knowledge Models (Ontology/Semantic Web)
1. Paper providing background about Semantic Web

2. Introduction to using Protegé to build OWL ontologies ([http://130.88.198.11/tutorials/protegeowltutorial/resources/ProtegeOWLTutorialP4_v1_3.pdf](http://130.88.198.11/tutorials/protegeowltutorial/resources/ProtegeOWLTutorialP4_v1_3.pdf))

3. Follow-up paper about common errors using Protegé to model things
Rector, A., N. Drummond, M. Horridge,J. Rogers, H. Knublauch, R. Stevens, H. Wang, C. Wroe. 20__ OWL Pizzas:
Practical Experience of Teaching OWL-DL: Common Errors & Common Patterns
DOI:10.1007/978-3-540-30202-5_5

4. Berners-Lee, T. J. Hendler and O. Lissila. 2001. The Semantic Web. Scientific American, May 2001. 
 http://www.scientificamerican.com/article/the-semantic-web/


## Protege and OWL
### A. Tutorials
http://130.88.198.11/tutorials/protegeowltutorial/

Above intro (E.1) is there, along with others, and errata.

Note: there seem to be some errors in the protege tutorial! e.g, I tried over and over to get it to create the closure axiom. It can't. A different version of Errata is linked from above page, but this one made me feel vindicated.
http://130.88.198.11/tutorials/protegeowltutorial/errata/errata_v1_1.php
