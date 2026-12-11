## Ecoli-GEM: Genome-scale metabolic model for Escherichia coli

[![Version](https://badge.fury.io/gh/SysBioChalmers/Ecoli-GEM.svg)](https://badge.fury.io/gh/sysbiochalmers/Ecoli-GEM)  
[![Zenodo](https://zenodo.org/badge/{{Zenodo ID}}.svg)](https://zenodo.org/badge/latestdoi/{{Zenodo ID}})  
[![Gitter chat](https://badges.gitter.im/SysBioChalmers/Ecoli-GEM.svg)](https://gitter.im/SysBioChalmers)

Manuscript in preparation.


#### Description

This repository contains the latest version the Ecoli-GEM, a genome scale metabolic model of _Escherichia coli str. K-12 substr. MG1655_. 


#### Citation

The latest version of the E. coli GEM, iML1515, was taken from BiGG Models with the following publication:
  > Monk, J.M., Lloyd, C.J., Brunk, E. et al (2017). iML1515, a knowledgebase that computes Escherichia coli traits. Nat Biotechnol 35, 904–908 [doi:10.1038/nbt.3956](https://doi.org/10.1038/nbt.3956)

#### Keywords

**Utilisation:** experimental data reconstruction; multi-omics integrative analysis; _in silico_ strain design; model template  
**Field:** metabolic-network reconstruction  
**Type of model:** reconstruction; curated  
**Model source:** [EscherichiaColi](https://doi.org/10.1038/nbt.3956)   
**Omic source:** {{ genomics; metabolomics }}  
**Taxonomic name:** _Escherichia coli str. K-12 substr. MG1655_   
**Taxonomy ID:** [taxonomy:511145](https://identifiers.org/taxonomy:511145)   
**Genome ID:** [insdc.gca:GCA_000005845.2](https://identifiers.org/insdc.gca:GCA_000005845.2)   
**Metabolic system:** {{ general metabolism }}  
**Cell type:** Prokaryotic 
**Strain:** MG1655  
**Condition:** {{ aerobic; glucose-limited; defined media }}  


### Installation

You can obtain the latest version of Ecoli-GEM in multiple ways:

1) Download the model from the 'model' folder.
2) Download the full latest release as a ZIP file (see releases)
3) Clone the main branch of the repository, using an installation of git on your computer or server.

For contributions to Ecoli-GEM, we recommend that you start an issue, or you fork the repository to start your own Git-repository and create a pull-request to share your suggestions to the model.


### Usage

The model is available in 6 different formats (.json, .mat, .txt, .xlsx, xml, .yml).
We recommend using the SBML-formatted model (.xml) together with the COBRA Toolbox.
This toolbox is available for Matlab [COBRA Toolbox](https://github.com/opencobra/cobratoolbox) or Python [cobrapy](https://github.com/opencobra/cobrapy).


### Contributing

Contributions are always welcome! Please read the [contributing guideline](.github/CONTRIBUTING.md) to get started.


### Contributors

Code contributors are reported automatically by GitHub under [Contributors](https://github.com/SysBioChalmers/Ecoli-GEM/graphs/contributors), while other contributions come in as [Issues](https://github.com/SysBioChalmers/Ecoli-GEM/issues).
