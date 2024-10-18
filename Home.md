This Wiki holds information about the mzTab format as well as associated projects and tools that make the use of mzTab easier - for developers as well as end-users.

## Introduction

mzTab is a standard format developed by the Proteomics Standards Initiative (PSI). mzTab is a flexible tab-delimited file that can capture identification and quantification results coming from mass spectrometry (MS)-based proteomics and metabolomics approaches. We here present an open-source Java Application Programming Interface (API) for mzTab called [**jmzTab**](https://github.com/PRIDE-Utilities/jmztab).

The software allows easy and efficient processing of mzTab files, providing read and write capabilities, and is designed to be embedded in other software packages. The second key feature of the jmzTab model is its flexible framework to maintain the logical integrity between the metadata and the table-based sections in the files. As an example implementation, we also describe a Graphical User Interface (GUI)-based tool that can be used to validate and convert mzTab files from PRIDE XML and MzIdentML.

## mzTab-M files as supplementary files

- [Automated Annotation of Sphingolipids Including Accurate Identification of Hydroxylation Sites Using MS n Data - PubMed](https://pubmed.ncbi.nlm.nih.gov/33003696/)
  - [The supplementary files](https://pubs.acs.org/doi/suppl/10.1021/acs.analchem.0c03016/suppl_file/ac0c03016_si_002.zip)

## mzTab-M files in MetaboLights

### mzTab version 2 data

- [MTBLS2984](https://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS2984/FILES/)

### mzTab version 1 data

- [MTBLS38](https://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS38/FILES/)
- [MTBSL362](https://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBSL362/FILES/)
- [MTBLS1108](https://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS1108/FILES/)

## mzTab Format File

mzTab is a tab-delimited text file format to report proteomics results. The **format specification version 1.0.0** can be found in the mzTab repository:
> [mzTab\_format\_specification.docx](../tree/master/specification_document/mzTab_format_specification.docx)
<br/>
> [mzTab format specification.pdf](../tree/master/specification_document/mzTab_format_specification.pdf)

mzTab **example files** can also be found in the repository (see [Example files](Examples)).

A quick introduction to the mzTab format is the **20 minute guide to mzTab** ([PDF](../tree/master/specification_document/20minute_guide_mzTab.pdf), [docx](../tree/master/specification_document/20minute_guide_mzTab.docx)).

## jmzTab API

The main principle behind the design of the [**jmzTab**](https://github.com/PRIDE-Utilities/jmztab) core model is to provide an independent light-weight architecture for simplifying the integration of the library in different proteomics/metabolomics software applications. Users can integrate the model into their applications, without the need any other third-party packages. Especially, when users want to recode the model by using other programming languages, and migrates [**jmzTab**](https://github.com/PRIDE-Utilities/jmztab) API into other heterogeneous system.

We provide a [tutorial](https://github.com/PRIDE-Utilities/jmztab/wiki/Home) document and a couple of demos to help you to create [metadata](https://github.com/PRIDE-Utilities/jmztab/wiki/jmzTab-Metadata) and [fill data](https://github.com/PRIDE-Utilities/jmztab/wiki/jmzTab-Columns) by calling [**jmzTab**](https://github.com/PRIDE-Utilities/jmztab) API.

When you use jmzTab library, please cite the following publication:

  * **[Qing-Wei Xu et al., Proteomics 2014; Jun;14(11):1328-32](http://onlinelibrary.wiley.com/doi/10.1002/pmic.201300560/abstract). [PDF File](http://onlinelibrary.wiley.com/doi/10.1002/pmic.201300560/pdf).  [PubMed record](http://www.ncbi.nlm.nih.gov/pubmed/24659499).**
