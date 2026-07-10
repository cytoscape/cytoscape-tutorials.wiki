<img src="https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/Cytoscape_3_tutorials_1000.png" width="350">

# Getting Started
| <img src="https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_map-marker_50_0_f17605_none.png" width="40"/>[Tour of Cytoscape](https://cytoscape.github.io/cytoscape-tutorials/protocols/tour-of-cytoscape/#/) | 
| :--- |
| **New to Cytoscape?** This tutorial gives you a high-level introduction to Cytoscape's capabilities and features, and directs you to detailed training content for each step. |

### Recommended Exercises
| <img src="https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_map-marker_50_0_f17605_none.png" width="40"/>[Basic Data Visualization](https://cytoscape.github.io/cytoscape-tutorials/protocols/basic-data-visualization/#/) | <img src="https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_map-marker_50_0_f17605_none.png" width="40"/>[RNA-Seq Data Analysis](https://cytoscape.org/cytoscape-tutorials/protocols/rna-seq-data-analysis/#/) | <img src="https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_map-marker_50_0_f17605_none.png" width="40"/>[Differentially Expressed Genes](https://cytoscape.org/cytoscape-tutorials/protocols/differentially-expressed-genes/#/) | 
| :--- | :--- | :--- |
| Evaluating expression data in the context of networks. | Workflow for network analysis of differentially expressed genes from an RNA-Seq experiment. | Network analysis workflow for differentially expressed genes. |

# [Protocols](#protocols-1)
| [Cytoscape Apps](#cytoscape-apps) | [Data Visualization](#data-visualization) | [Importing Data](#importing-networks-and-tables) | [Network Analysis](#network-analysis) | [Exporting and Publishing](#exporting-and-publishing)  |
| :---: | :---: | :---: | :---: | :---: |
| ![Cytoscape Apps](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_plus-square_70_0_f17605_none.png "Cytoscape Apps") | ![Data Visualization](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_eye_70_0_f17605_none.png "Data Visualization") | ![Importing Data](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_download_70_0_f17605_none.png "Importing Data")| ![Network Analysis](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_gears_70_0_f17605_none.png "Network Analysis") | ![Exporting and Publishing](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_share-square-o_70_0_f17605_none.png "Exporting and Publishing") |
| How to use apps in your research | Transforming tables into network biology visualizations |  Loading networks and datasets from a variety of sources | Using topology and graph theory to make sense of networks | Saving and sharing your work effectively |

# [Presentations](#presentations-1) 
| [Introduction](#introduction) | [Visualization](#visualization) | [Automation](#automation) | [Modules](#modules) | 
| :---: | :---: | :---: | :---: |
| ![Introduction](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_map-marker_50_0_f17605_none.png "Introduction") | ![Visualization](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_eye_70_0_f17605_none.png "Visualization") | ![Automation](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-mfizz_2-3_script_70_0_f17605_none.png "Automation") | ![Modules](https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/material-icons_3-0-1_view-module_70_0_f17605_none.png "Modules") | 
| Introductory presentations | Visualization of networks and data | Automation presentations | Presentation modules | 

# Join the Community
### Create your own Cytoscape protocol
Learn how to create your own Cytoscape protocol using our [Making Cytoscape Tutorials](https://cytoscape.org/cytoscape-tutorials/protocols/making-tutorials/#/) protocol.

### Sharing
Please feel free to use, share, copy or adapt any of the training materials you find here. They are all implicitly published under the CC0 waiver for maximum reuse potential.

### PDFs
You can produce PDFs of any protocol by simply appending ```?print-pdf``` to the end of the base url ([example](https://cytoscape.github.io/cytoscape-tutorials/protocols/basic-data-visualization/?print-pdf)) and then print or save as PDF in *landscape* orientation for the best result.

# Protocols
## Cytoscape Apps
| [stringApp](https://cytoscape.github.io/cytoscape-tutorials/protocols/stringApp/#/) | 
| :--- |
| Provides exercises for importing networks from the STRING database via simple queries from within Cytoscape, as well as layout, data overlays, enrichment analysis and more. |

| [WikiPathways App](https://cytoscape.github.io/cytoscape-tutorials/protocols/wikipathways-app/#/) | 
| :--- |
| Presents three workflows for visualizing experimental data on pathways from WikiPathways and using the built-in ID mapping functionality of Cytoscape to support data overlays. Workflows include a basic use case, working with multiple pathways and a network analysis scenario. | 

| [Enrichment Table](https://cytoscape.org/cytoscape-tutorials/protocols/enrichmenttable-app/#/title)|
| :--- |
| The Enrichment Table App provides the functionality of functional enrichment analysis for any network loaded into Cytoscape using [g:Profiler's web service](https://biit.cs.ut.ee/gprofiler/gost).|

| [EnrichmentMap Pipeline](https://cytoscape.github.io/cytoscape-tutorials/protocols/enrichmentmap-pipeline/#/)|
| :--- |
| A step-by-step protocol explaining how to complete pathway enrichment analysis using [g:Profiler](https://biit.cs.ut.ee/gprofiler/) (filtered gene list) and [GSEA](http://software.broadinstitute.org/gsea/index.jsp) (unfiltered, whole genome, ranked gene list), followed by visualization and interpretation using [EnrichmentMap](http://apps.cytoscape.org/apps/enrichmentmap) in Cytoscape.|

| [scNetViz - Single-cell RNASeq analysis](https://cytoscape.org/cytoscape-tutorials/protocols/scnetviz-single-cell-rnaseq-analysis/#/)
| :--- | 
| This tutorial includes two basic use cases, working with data from the EMBL-EBI Single Cell Expression Atlas, or local data. After loading the data into Cytoscape from local files or through the browser, we will generate plots from the data, perform differential expression analysis, generating networks from the top genes, and functionally characterize and visualize the networks. |

| [Legend Creator](https://cytoscape.github.io/cytoscape-tutorials/protocols/legend-creator/#/) |
| :--- |
| Describes how to use the Legend Creator App to generate legends representing the visual mappings used in network visualizations. |

| [Cytoscape and NDEx](https://htmlpreview.github.io/?https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/protocols/cytoscape-and-ndex/index.html#/) | 
| :--- |
| In this tutorial, you will learn how to find networks in NDEx, load networks into Cytoscape and export networks to NDEx. |

| [Cytoscape Ecosystem Tutorial](https://htmlpreview.github.io/?https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/protocols/cytoscape-ecosystem-tutorial/index.html#/) | 
| :--- |
| Cytoscape is a well-known bioinformatics tool for displaying and exploring biological networks. The Cytoscape Ecosystem extends beyond the desktop software to include web apps (like cytoscape.js), community-contributed collections of networks (NDEx) and apps (AppStore), and the CyREST programmatic interface. Programmatic access and interactive display via R, Python and JS enable a broad range of applications in network analysis and visualization, leveraging the Cytoscape Ecosystem. |

| [clusterMaker App](https://htmlpreview.github.io/?https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/protocols/clustermaker-app/index.html#/) | 
| :--- |
| The clusterMaker app provides functionality for clustering, dimensionality reduction and ranking. This tutorial describes how the various algorithms can be used together to explore a data set and how to integrate it with other Cytoscape apps and capabilities, using two types of data; protein-protein interaction data from the STRING database, and expression data from a yeast heat shock experiment. |

| [OpenCytoscapeWeb](https://cytoscape.github.io/cytoscape-tutorials/protocols/opencyweb/#/) |
| :--- |
| Describes how to use the OpenCytoscapeWeb App to open current network view in Cytoscape Web https://web.cytoscape.org. |

## Data Visualization
| [Basic Data Visualization](https://cytoscape.github.io/cytoscape-tutorials/protocols/basic-data-visualization/#/) | 
| :--- |
| Presents a scenario of how expression data can be assessed in the context of networks to tell a biological story through data visualization. |

| [Network Layout](https://cytoscape.github.io/cytoscape-tutorials/protocols/network-layout/#/) |
| :--- | 
| Overview of automatic layout algorithms in Cytoscape and how to apply layouts. |

| [Custom Graphics and Labels](https://cytoscape.github.io/cytoscape-tutorials/protocols/custom-enhanced-graphics-style/#/) |
| :--- | 
| Overview of using Custom Graphics to add graphs, charts and other graphics to nodes. |

| [Group Nodes](https://cytoscape.github.io/cytoscape-tutorials/protocols/group-nodes/#/) |
| :--- |
| Overview of how to use node grouping functions to manipulate graphs. |

| [Advanced Visualization: Adjusting the View](https://cytoscape.org/cytoscape-tutorials/protocols/advanced-view/#/) |
| :--- | 
| A short protocol describing how to adjust the network view. |

| [Advanced Visualization: Style Properties](https://cytoscape.org/cytoscape-tutorials/protocols/advanced-style-properties/#/) |
| :--- | 
| A short protocol describing advanced style options. |

| [Advanced Visualization: Working with Palettes](https://cytoscape.org/cytoscape-tutorials/protocols/advanced-palettes/#/) |
| :--- | 
| A short protocol describing how to work with color palettes. |

| [Advanced Visualization: Tuning Layouts](https://cytoscape.org/cytoscape-tutorials/protocols/advanced-tuning-layouts/#/) |
| :--- | 
| A short protocol describing how to tune layout algorithms. |

| [Advanced Visualization: Node Position](https://cytoscape.org/cytoscape-tutorials/protocols/advanced-node-position/#/) |
| :--- | 
| A short protocol describing the use of node position. |

| [Advanced Visualization: Graphics](https://cytoscape.org/cytoscape-tutorials/protocols/advanced-graphics/#/) |
| :--- | 
| A short protocol describing how to add graphics to nodes. |

| [Advanced Visualization: Working with Annotations](https://cytoscape.org/cytoscape-tutorials/protocols/advanced-annotations/#/) |
| :--- | 
| A short protocol describing how to add annotations in Cytoscape. |

| [Advanced Visualization: Animations](https://cytoscape.org/cytoscape-tutorials/protocols/advanced-animation/#/) |
| :--- | 
| A short protocol describing how to use animations in Cytoscape. |

| [Advanced Visualization: Font Properties](https://cytoscape.org/cytoscape-tutorials/protocols/advanced-font-properties/#/) |
| :--- | 
| A short protocol reviewing options for font properties. |

## Importing Networks and Tables
| [Loading Networks](https://cytoscape.github.io/cytoscape-tutorials/protocols/loading-networks/#/) | 
| :--- |
| This tutorial describes the details of importing an existing network and applying a layout. | 

| [Importing Data From Tables](https://cytoscape.github.io/cytoscape-tutorials/protocols/importing-data-from-tables/#/) | 
| :--- |
| This tutorial describes how to import expression data from a spreadsheet, and how to link it to already loaded networks. |

| [Importing Network From Table](https://cytoscape.org/cytoscape-tutorials/protocols/importing-network-from-table/#/) | 
| :--- |
| This tutorial describes how to import a network from tabular data. |

| [Identifier Mapping](https://cytoscape.org/cytoscape-tutorials/protocols/identifier-mapping/#/) |
| :--- |
| This protocol will show you how to map or translate identifiers from one database to another, to facilitate data visualization. |

## Network Analysis
| [Differentially Expressed Genes Network Analysis](https://cytoscape.org/cytoscape-tutorials/protocols/differentially-expressed-genes/#/)|
| :--- |
| Describes a network analysis workflow in Cytoscape for a set of differentially expressed genes. Includes retrieving relevant networks, network functional enrichment analysis and integration and visualization of experimental data.|

| [Affinity Purification-Mass Spectrometry Network Analysis](https://cytoscape.org/cytoscape-tutorials/protocols/AP-MS-network-analysis/#/)|
| :--- |
| This protocol describes how to use data from an affinity purification-mass spectrometry experiment to to generate relevant interaction networks, enriching the networks with information from public resources, analyzing the networks and creating effective visualizations.|

| [RNA-Seq Data Network Analysis](https://cytoscape.org/cytoscape-tutorials/protocols/rna-seq-data-analysis/#/)|
| :--- |
| Describes a network analysis workflow for differentially expressed genes from an RNA-Seq experiment.|

| [Protein Interaction Analysis Using Cytoscape and NDEx](https://cytoscape.org/cytoscape-tutorials/protocols/protein-interaction-network-analysis-Cytoscape-NDEx/#/)|
| :--- |
| This protocol describes how to use Cytoscape, NDEx, and NDEx Integrated Query (IQuery) to work with protein interaction data. It covers some of the same topics as the AP-MS protocol above, starting with the same dataset but describes the use of NDEx, coupled with IQuery, as a source of reference networks, relevant pathways, and drug, disease, and tissue-association information, plus the use of NDEx as means for storing and sharing analysis results.|

| [Variant Data Analysis](https://cytoscape.org/cytoscape-tutorials/protocols/variant-data-analysis/#/)|
| :--- |
| Demonstrates network retrieval from the STRING database, basic analysis, TCGA data loading and visualization.|

| [EnrichmentMap Pipeline](https://cytoscape.github.io/cytoscape-tutorials/protocols/enrichmentmap-pipeline/#/)|
| :--- |
| A step-by-step protocol explaining how to complete pathway enrichment analysis using [g:Profiler](https://biit.cs.ut.ee/gprofiler/) (filtered gene list) and [GSEA](http://software.broadinstitute.org/gsea/index.jsp) (unfiltered, whole genome, ranked gene list), followed by visualization and interpretation using [EnrichmentMap](http://apps.cytoscape.org/apps/enrichmentmap) in Cytoscape.|

| [Functional Enrichment](https://cytoscape.github.io/cytoscape-tutorials/protocols/functional-enrichment/#/) |
| :--- |
|  Presents a functional enrichment workflow, including: Finding networks and pathways, integrating and exploring data, performing and displaying functional enrichment analysis. |

| [Pathway Figure Gene Set Analysis](https://cytoscape.org/cytoscape-tutorials/protocols/pathway-figure-gene-set-analysis/#/)
| :--- | 
| This protocol describes how to visualize data on the gene set extracted from a published pathway figure, create a network from it, perform functional enrichment, and include the original figure for comparison. |

| [Filtering by Selection](https://cytoscape.github.io/cytoscape-tutorials/protocols/filtering-by-selection/#/) |
| :--- | 
| Introduction to techniques for filtering and editing a network, such as applying filters to remove low-confidence edges, and performing basic network edits. |

## Exporting and Publishing
| [Saving Results](https://cytoscape.github.io/cytoscape-tutorials/protocols/saving-results/#/) |
| :--- |
| Overview of options for saving and exporting results from Cytoscape. |

# Presentations
## Introduction
Basic introductions to network biology and Cytoscape for a variety of research applications. This is a great place to start if you are new to the _joy of networks_.

|[Introduction to Cytoscape and Network Biology](https://cytoscape.org/cytoscape-tutorials/presentations/intro-cytoscape-2024b-ucsf.html#/) - University of California at San Francisco, 24 October 2024|
| :--- |
| An introduction to Network Biology and how to use Cytoscape. Review of the major applications of network biology; How to finding relevant networks and pathways; Importing your data; Network analyses, layout and visualization; Example workflows. |

|[Introduction to Cytoscape for Omics Analysis](https://cytoscape.org/cytoscape-tutorials/presentations/intro-cytoscape-2021-ismb.html#/) - ISMB/ECCB 2021, July 22-23, 2021|
| :--- |
| An introduction to Cytoscape as part of the ISMB/ECCB tutorial on Reproducible omics data analysis workflows. |


|[C3 Bootcamp - Protein Day](https://cytoscape.org/cytoscape-tutorials/presentations/c3-proteins-networks-2025.html#/) - UCSF, November 6 2025|
| :--- |
| An introduction to proteomics, networks and Cytoscape. |

|[Introduction to Cytoscape and Network Biology](https://cytoscape.org/cytoscape-tutorials/presentations/intro-cytoscape-2026-ismb.html#/) - ISMB, July 12, 2026|
| :--- |
| Part 1/2 of Tutorial IP6: Network Biology Workflows with Cytoscape and NDEx: Visualization, Analysis, Sharing, Automation, and Apps |

## Visualization 
These talks focus on the challenge of data visualization and the benefits of using networks to meet these challenges. Cytoscape provides a tons of features dedicated to network visualization.

|[Data visualization with Cytoscape](https://cytoscape.org/cytoscape-tutorials/presentations/data-visualization-2024b-ucsf.html#/) - University of California at San Francisco, 25 October 2024|
| :--- |
| Dive deeper into data visualization with Cytoscape. Learn some approaches to effective communication through network visualizations; Master network layouts and data visualization; Learn some of the new, advanced visualization features of Cytoscape; Know where to find relevant Cytoscape apps and tutorials. |

|[Network Visualization](https://cytoscape.org/cytoscape-tutorials/presentations/network-visualization.html#/) - Flatiron Institute, New York, October 2017|
| :--- |
| Network Visualization with Cytoscape. Identify relevant types and sources of networks; various approaches to network visualization; when and how to use Cytoscape; publish, share and export networks online. |

|[Cytoscape and STRING](https://cytoscape.org/cytoscape-tutorials/presentations/cytoscape-and-string-2018-cpr#/) - University of Copenhagen, Copenhagen, November 2018|
| :--- |
| Visualizing and Analyzing Biological Networks with STRING and Cytoscape. |

|[Single Cell Network Visualization](https://docs.google.com/presentation/d/1ll7wNyUAyfA52gj5A5w3TTA3lCw4ufcllTWCzIJLKPk/edit?usp=sharing) - Gladstone & University of California San Francisco, March 2021|
| :--- |
| With the scNetViz app, you can access single-cell RNA-seq datasets from EBI and HCA atlases or load your own count matrixes and then generate cell plots (tSNE, UMAP), perform differential expression (DE) analysis, generate heatmaps and violin plots, and reconstruct interaction networks from your top DE genes per cluster or category. Data overlay and enrichment analysis in Cytoscape is also facilitated by the app. |

## Automation
These presentations cover how to access and control Cytoscape programmatically through the CyREST interface, via RCy3 (R) and py4cytoscape (Python). Also check out Cytoscape's [collection of automation scripts and notebooks](http://automation.cytoscape.org/).

|[Advanced Automation in Cytoscape](https://cytoscape.org/cytoscape-tutorials/presentations/advanced-automation-2024.html#/) - Virtual, San Francisco, May 2024|
| :--- |
| Learn how to access and control Cytoscape from R and Python. Integrate Cytoscape into your bioinformatics pipelines involving any type of data and network analysis or visualization challenge. |

|[Cytoscape Automation in R using RCy3](https://cytoscape.org/cytoscape-tutorials/presentations/bioc2018_Rcy3_intro.html#/) - BioC, 2018, Toronto|
| :--- |
| Cytoscape Automation in R using Rcy3 |

|[Advanced Automation in Cytoscape](https://cytoscape.org/cytoscape-tutorials/presentations/advanced-automation-2026-ismb.html#/) - ISMB, July 12, 2026|
| :--- |
| Part 2/2 of Tutorial IP6: Network Biology Workflows with Cytoscape and NDEx: Visualization, Analysis, Sharing, Automation, and Apps |


## Modules
These modular sets of slides cover isolated topics and are meant to be resused and combined into proper presentations (like the ones listed above). Browse these before you make your own and please consider contributing your presentation modules here for others to reuse.

| [Intro to Cytoscape](https://cytoscape.org/cytoscape-tutorials/presentations/modules/intro-cytoscape/index.html#/) |
| :--- |
| Introduction to Cytoscape including Cytoscape Apps, network and data loading and exporting visualizations. |

| [Intro to Network Biology](https://cytoscape.org/cytoscape-tutorials/presentations/modules/intro-network-biology/index.html#/)|
| :--- |
| Introduction to Network Biology. Review of networks applications in research. |

| [Finding Network Data](https://cytoscape.org/cytoscape-tutorials/presentations/modules/finding-network-data/index.html#/)|
| :--- |
| Finding Network Data. Review of public network and pathway databases accessible from Cytoscape. |

| [Network Analysis](https://cytoscape.org/cytoscape-tutorials/presentations/modules/network-analysis/index.html#/) |
| :--- |
| Network Analysis. Review of analytical approaches and tools. |

|[Network Visualization](https://cytoscape.org/cytoscape-tutorials/presentations/modules/network-visualization/index.html#/) |
| :--- |
| Network Visualization. Network depiction, data mapping, layouts and animation. |

|[Advanced Visualization](https://cytoscape.org/cytoscape-tutorials/presentations/modules/advanced-visualization/index.html#/)|
| :--- |
| Advanced Visualization: Tips and tricks. |

|[Complexes](https://cytoscape.org/cytoscape-tutorials/presentations/modules/complexes/index.html#/)|
| :--- |
| Enriching PPI networks with complexes: Sources of protein complex data and using complex data in Cytoscape. |

|[Group Visualization](https://cytoscape.org/cytoscape-tutorials/presentations/modules/group-visualization/index.html#/)|
| :--- |
| Working with Groups in Cytoscape. Manipulating groups, groups visualization and configuration. |

|[Ten Simple Rules](https://cytoscape.org/cytoscape-tutorials/presentations/modules/ten-simple-rules/index.html#/)|
| :--- |
| From *Ten simple rules to create biological network figures for communication* (manuscript in review) . |

|[Network Taxonomy](https://cytoscape.org/cytoscape-tutorials/presentations/modules/network-taxonomy/index.html#/)|
| :--- |
| Network Taxonomy. Pathways, Interactions and Similarity. |

|[Network Visualization Challenge](https://cytoscape.org/cytoscape-tutorials/presentations/modules/network-challenge/index.html#/)|
| :--- |
| Making sense out of biological networks. |

|[PPI Data Sources](https://cytoscape.org/cytoscape-tutorials/presentations/modules/data-sources/index.html#/)|
| :--- |
| PPI Data Sources. Reviews public sources of PPI data, including relevant experimental techniques, computational techniques and public repositories. |

***

### Questions

Contact [Cytoscape Help Desk](https://groups.google.com/forum/#!forum/cytoscape-helpdesk) with any questions about Cytoscape usage. 

To report any issues with the tutorial content, click "Issues" above and open a new issue.