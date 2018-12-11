# Step 3: Piloting a bioinformatics project
Once the wet laboratory assay is in-development and has begun generating sequencing data, the bioinformatician may start piloting the bioinformatics pipeline (Step 3, **Figure 4**). Generating a pipeline for analyses may take several weeks (**Table 3**). During this time, the bioinformatician will be testing bioinformatic tools and adjusting their parameters, identifying quality control (QC) metrics, and visualizing results. If no bioinformatics tools are available for the analysis, the bioinformatician may write custom tools, which may take several months (**Table 3**). Most tools are written for Linux operating systems. As the bioinformatician pilots the pipeline, they will need the experimental design and QC metrics from the laboratory, and the metadata from the epidemiologists. Communication between the laboratory and bioinformatician(s) help determine whether bioinformatics analyses are incorrect due to the laboratory assay, or due to the bioinformatics tool itself. Metadata from the epidemiologists can help determine how the bioinformatics analyses might contribute to outbreak investigations, as well as actualize the reporting format.

| Task | Appropriate minimal timescale |
| --- | --- |
| Performing a routine analysis | Weeks (depending on amount of data ) |
| Developing a new algorithm | Months |
| Developing a new publicly accessible tool | 1 year |
| Building a web-accessible database | 6-12 months |  

<sub>**Table 3: Time estimates for bioinformatics tasks.** This chart is copied from [Conrad Bessant’s presentation](ftp://ftp.ebi.ac.uk/pub/training/2018/Bioinformatics_for_Core_Facilities_Managers/Day_3/Conrad_Bessant_collaborative_team_working/) from the EMBL-EBI course. “Bioinformatics for Core Facility Managers” and “Bioinformatics for Principal Investigators.” Dr. Bessant warns that these are rough estimates, and depends on the project objective, bioinformaticians’ experience, and resources at hand.</sub>

# Step 4: Creating a production level pipeline
Once the bioinformatics pipeline is mostly finalized, the bioinformatician may turn these analysis pipelines into production level pipelines. To build a production level pipeline, bioinformaticians may need to work with IT staff (as in **Table 1**) to make sure the code is efficient, scalable, and robust. These production level pipelines then need to be reproducible and accessible to users. To ensure reproducibility, the bioinformatician should be familiar with preserving compute environments (with tools such as Docker) and version control (with git or mercurial). To make pipelines accessible to laboratory staff, they may consider packaging their tools into commercial GUIs such as BioNumerics, DNANexus, or Geneious, or open source platforms such as Galaxy.  

The reproducibility of these pipelines will be essential for regulations and accreditation. Since one role of state public health laboratories is to provide diagnostic results to physicians for patient care management, all data analysis must meet the Clinical Laboratory Improvement Act of 1988 (CLIA) standards for quality and reproducibility. Data and/or its interpretation cannot be used for diagnostic or treatment purposes unless the testing from which it is derived has met accreditation requirements. Until the bioinformatics pipelines are certified, results should be reported with disclaimers and methods. 

Lastly, bioinformatics output will eventually need to be integrated into quality management systems.
