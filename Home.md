<img src="https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/Cytoscape_3_tutorials_1000.png" width="350">

[Cytoscape](http://www.cytoscape.org/) is an open source bioinformatics platform for visualizing molecular interaction networks and integrating these with expression profiles and other high throughput data sets.  This is a collection of protocols, tutorials and workflows for Cytoscape and Cytoscape Apps, ranging from introductory training to advanced analysis.

Our protocols are organized into categories below. Complete listings are available here:  **[presentations](https://cytoscape.github.io/cytoscape-tutorials/contents/#/presentations)**,   **[modules](https://cytoscape.github.io/cytoscape-tutorials/contents/#/modules)** and **[protocols](https://cytoscape.github.io/cytoscape-tutorials/contents/#/protocols)**. For automation examples, check out the **[collection of scripted workflows](https://github.com/cytoscape/cytoscape-automation/tree/master/for-scripters)**.

For Cytoscape automation documentation and sample scripts, see [Cytoscape automation home](https://github.com/cytoscape/cytoscape-automation/wiki)
# Getting Started
| <img src="https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_map-marker_50_0_f17605_none.png" width="40"/>[Tour of Cytoscape](https://cytoscape.github.io/cytoscape-tutorials/protocols/tour-of-cytoscape/#/) | 
| :--- |
| **New to Cytoscape?** Our "Tour of Cytoscape" tutorial gives you a high-level introduction to Cytoscape's capabilities and features, and directs you to detailed training content for each step.|

### Recommended Exercises
| <img src="https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_map-marker_50_0_f17605_none.png" width="40"/>[Basic Data Visualization](https://cytoscape.github.io/cytoscape-tutorials/protocols/basic-data-visualization/#/) | <img src="https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_map-marker_50_0_f17605_none.png" width="40"/>[Functional Enrichment](https://cytoscape.github.io/cytoscape-tutorials/protocols/functional-enrichment/#/) | 
| :--- | :--- |
| Presents a scenario of how expression data can be assessed in the context of networks to tell a biological story through data visualization. | Presents a functional enrichment workflow, including: Finding networks and pathways, integrating and exploring data, performing and displaying functional enrichment analysis. |

# Categories
| [Cytoscape Apps](#cytoscape-apps) | [Data Visualization](#data-visualization) | [Importing Data](#importing-networks-and-tables) | [Network Analysis](#network-analysis) | [Exporting and Publishing](#exporting-and-publishing)  |
| :---: | :---: | :---: | :---: | :---: |
| ![Cytoscape Apps](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_plus-square_70_0_f17605_none.png "Cytoscape Apps") | ![Data Visualization](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_eye_70_0_f17605_none.png "Data Visualization") | ![Importing Data](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_download_70_0_f17605_none.png "Importing Data")| ![Network Analysis](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_gears_70_0_f17605_none.png "Network Analysis") | ![Exporting and Publishing](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_share-square-o_70_0_f17605_none.png "Exporting and Publishing") |
| How to use apps in your research | Transforming tables into network biology visualizations |  Loading networks and datasets from a variety of sources | Using topology and graph theory to make sense of networks | Saving and sharing your work effectively |

#### Sharing
Please feel free to use, share, copy or adapt any of the training materials you find here. They are all implicitly published under the CC0 waiver for maximum reuse potential.

#### PDFs
You can produce PDFs of any protocol by simply appending ```?print-pdf``` to the end of the base url ([example](https://cytoscape.github.io/cytoscape-tutorials/protocols/basic-data-visualization/?print-pdf)) and then print or save as PDF in *landscape* orientation for the best result.

# Protocols
## Cytoscape Apps
| [stringApp](https://cytoscape.github.io/cytoscape-tutorials/protocols/stringApp/#/) | 
| :--- |
| Provides exercises for importing networks from the STRING database via simple queries from within Cytoscape, as well as layout, data overlays, enrichment analysis and more. |

| [WikiPathways App](https://cytoscape.github.io/cytoscape-tutorials/protocols/wikipathways-app/#/) | 
| :--- |
| Presents a basic workflow for visualizing experimental data on pathways from WikiPathways and using the built-in ID mapping functionality of Cytoscape to support data overlays. | 

## Data Visualization
| [Basic Data Visualization](https://cytoscape.github.io/cytoscape-tutorials/protocols/basic-data-visualization/#/) | 
| :--- |
| Presents a scenario of how expression data can be assessed in the context of networks to tell a biological story through data visualization. |

| [Visualizing Data](https://cytoscape.github.io/cytoscape-tutorials/protocols/mapping-data/#/) |
| :--- | 
| Outlines the common use of expression data in Cytoscape to set the visual attributes of the nodes in a network. The result is a powerful visualization, portraying functional relation and experimental response at the same time. |

| [Network Layout](https://cytoscape.github.io/cytoscape-tutorials/protocols/network-layout/#/) |
| :--- | 
| Overview of automatic layout algorithms in Cytoscape and how to apply layouts. |


## Importing Networks and Tables
| [Loading Network Data](https://cytoscape.github.io/cytoscape-tutorials/protocols/loading-network-data/#/) | 
| :--- |
| This tutorial describes the details of importing an existing network and applying a layout. | 

| [Loading Omics Data](https://cytoscape.github.io/cytoscape-tutorials/protocols/loading-omics-data/#/) | 
| :--- |
| This tutorial describes how to load expression data from a spreadsheet, and how to link it to already loaded networks. |

## Network Analysis
| [Functional Enrichment](https://cytoscape.github.io/cytoscape-tutorials/protocols/functional-enrichment/#/) |
| :--- |
|  Presents a functional enrichment workflow, including: Finding networks and pathways, integrating and exploring data, performing and displaying functional enrichment analysis. |

| [Filtering by Selection](https://cytoscape.github.io/cytoscape-tutorials/protocols/filtering-by-selection/#/) |
| :--- | 
| Introduction to techniques for filtering and editing a network, such as applying filters to remove low-confidence edges, and performing basic network edits. |

| [EnrichmentMap Pipeline](https://cytoscape.github.io/cytoscape-tutorials/protocols/enrichmentmap-pipeline/#/)|
| :-- |
| A step-by-step protocol explaining how to complete pathway enrichment analysis using [g:Profiler](https://biit.cs.ut.ee/gprofiler/) (filtered gene list) and [GSEA](http://software.broadinstitute.org/gsea/index.jsp) (unfiltered, whole genome, ranked gene list), followed by visualization and interpretation using [EnrichmentMap](http://apps.cytoscape.org/apps/enrichmentmap) in Cytoscape.|

## Exporting and Publishing
| [Saving Results ](https://cytoscape.github.io/cytoscape-tutorials/protocols/saving-results/#/) |
| :--- |
| Overview of options for saving and exporting results from Cytoscape. |

## Cytoscape Automation
| [Using Rcy3 ](https://cytoscape.github.io/cytoscape-tutorials/protocols/BIOC2018-RCy3-intro/#/) |
| :--- |
| Introduction to using [Bioconductor package RCy3](https://bioconductor.org/packages/release/bioc/html/RCy3.html) to directly communicate with Cytoscape from R. Three use cases are demonstrated including querying existing interaction databases with a set of genes to create network, creating a correlation network using aMatReader, and a basic enrichment anlaysis. Workshop given at [BIOC2018](http://bioc2018.bioconductor.org/). |

### Questions

Contact [Cytoscape Help Desk](https://groups.google.com/forum/#!forum/cytoscape-helpdesk) with any questions about Cytoscape usage. 

To report any issues with the tutorial content, click "Issues" above and open a new issue.