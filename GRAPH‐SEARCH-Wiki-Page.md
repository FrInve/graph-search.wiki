***

Visit us at http://geco.deib.polimi.it/graph-search

***

Our system is made fully available online. The primary URL to reach it is http://gmql.eu/graph-search. 
There may be times around the year when this will not be reachable due to maintenance activity. In such cases, we kindly ask visitors to refer to this alternative URL: http://geco.deib.polimi.it/graph-search. We apologize for any inconvenience.



```diff
- Check out our use cases! - 
``` 
They are described [here](./Use-Cases) and are featured on [GRAPH-SEARCH](http://gmql.eu/graph-search/) home page.

***

## Our motivation
Searching for information over graphs is rather intuitive, as users can express their requests as small graph queries. We consider these as a means for expressing graph searches over existing biomedical literature, providing an interesting new application for exploring the supporting literature of given research findings.

## What data does GRAPH-SEARCH contain?
We experiment with our approach on the broad spectrum of COVID-19 research, which has many aspects yet to be explored. Extensive text material is available, especially in the COVID-19 Open Research Dataset ([CORD-19](https://github.com/allenai/cord19)), a corpus of more than one million scientific studies' abstracts created to accelerate the research against the disease.
To make CORD-19 searchable with graph patterns, we summarize its content as a graph of ontological terms (from [UMLS](https://www.nlm.nih.gov/research/umls/index.html) terminology and [CIDO](https://github.com/cido-ontology/cido) ontology) that co-occur in the scientific abstracts.

## What is GRAPH-SEARCH?
GRAPH-SEARCH, a search engine for the exploration of COVID-19 scientific literature using small graph-based queries. GRAPH-SEARCH outputs a list of ranked publications relevant to the user query.
GRAPH-SEARCH is built on top of state-of-the-art graph and data technologies: [Neo4j](https://neo4j.com/product/neo4j-graph-database/), [MariaDB](https://mariadb.org/), [sciSpaCy](https://allenai.github.io/scispacy/), and [NetworkX](https://networkx.org/).

## GRAPH-SEARCH in numbers

`662.105 MINED PAPERS`

`128.249 CONCEPTS`

`47.198.965 RELATIONS`

**Check out our use cases on the [dedicated page](Use-Cases).**

***

_Acknowledgement_

The GRAPH-SEARCH application was designed and developed by [Francesco Invernici](https://frinve.com/), [Dr. Anna Bernasconi](https://annabernasconi.faculty.polimi.it/), and [Prof. Stefano Ceri](https://ceri.faculty.polimi.it/).

Deparment of Electronics, Information,and Bioengineering (DEIB), Politecnico di Milano

The authors acknowledge and thank [Luca Minotti](https://lucagrammer.github.io/?from=graph-search) for implementing the front-end of the GRAPH-SEARCH web application.

***
