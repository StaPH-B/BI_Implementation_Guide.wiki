The most difficult step in the project plan may be step 2, building wet and dry laboratory infrastructure. Building sequencing infrastructure has been extensively covered in [APHL’s Next Generation Sequencing Guide](https://www.aphl.org/aboutAPHL/publications/Documents/ID-NGS-Implementation-Guide102016.pdf), so this section will instead focus on building bioinformatics capability. Material in this chapter is reproduced/modified from course materials provided by Ewan Birney of EMBL-EBI and Contrad Bessant of Queen Mary University for the 2018 EMBL-EBI courses “Bioinformatics for Core Facility Managers” and “Bioinformatics for Principal Investigators.”

# Collaborate or hire? 
For bioinformatics analyses, before any equipment or software is purchased, the first consideration should be whether the laboratory should 1) collaborate/consult with a bioinformatician, or 2) hire bioinformatician(s). A hired bioinformatician is advantageous in that s/he will be solely dedicated to the laboratory’s projects, but the laboratory will need to handle hiring, training, management, and compute infrastructure. In contrast, a collaborator may already have the appropriate compute power and expertise for the specific project. The main assessment should be the collaborators’ track record, motivations, and data security. 

Most state PHLs do not have a bioinformatician. Still, bioinformatics analyses are no longer limited to those who know command line. As seen in the NEEPHLD Bioinformatics calls, most projects that involve sequencing and bioinformatics (such as PulseNet, NARMS) have outsourced the bioinformatics to the CDC. For example, the whole genome multi-locus sequence typing (wgMLST) pipeline for PulseNet is currently written by CDC bioinformaticians, and run on the CDC cluster using the BioNumerics 7.6 interface. If the needed bioinformatics tool(s) and/or custom pipeline(s) are already packaged for graphical user interfaces (GUI), a laboratorian can run the analyses and learn to interpret the data. Commercial GUIs include the CLC Genomics Workbench, Geneious, BioNumerics 7.6, and DNANexus, while an open-source GUI includes Galaxy. If the PHL needs help with interpreting the results, they could consult with or hire a bioinformatician. An in-house bioinformatician (or longer term collaboration) is generally not required until the PHL needs to build a custom bioinformatics pipeline. The bioinformatician should have knowledge of the command line, which will give them 1) full control of and the ability to update existing software, as well as 2) capability to write and develop new software.  

There are 4 main questions that should be asked before deciding which option to choose (**Figure 5**). First, the laboratory should consider i) type and ii) amount of bioinformatics work needed per project (from Chapter 3). If there are no pipelines to develop, or if there are only a few projects, it may be more beneficial to collaborate or consult with a bioinformatician rather than hire one. Next, the laboratory should determine whether compute infrastructure is in place, or could quickly be put into place for the bioinformatician to do analyses (see Section “Setting up compute infrastructure”). Lastly, the laboratory should try to identify potential training resources for the bioinformatician to grow, which will help with retention of staff. Currently, there is only 1 bioinformatician in each state PHL, which can make work isolating. A great resource for dealing with this can be found in the blog post, [“A guide for the lonely bioinformatician”](http://www.opiniomics.org/a-guide-for-the-lonely-bioinformatician/) by Mick Watson.  


![](https://github.com/StaPH-B/BI_Implementation_Guide/blob/master/figures/Figure5_BIHiring/Figure5_BIHiring.png)
<sub>Figure 5. Flowchart for deciding whether to collaborate with or hire a bioinformatician. A laboratory should consider these four steps in sequential order. Each question can be answered “yes” or “no”. If at any time, the answer leads to the pink arrows, the PHL should consider consulting instead. If all four elements have answers that follow the black arrows, the PHL should consider hiring.</sub>


# Choosing a bioinformatician  
Regardless of whether the laboratory chooses to collaborate or hire, the laboratory will need to consider the type of bioinformatician needed (**Figure 6**). Bioinformatics is an interdisciplinary field, where bioinformaticians may specialize on specific molecules (DNA, RNA, proteins, metabolites) and/or organisms (viruses, bacteria, fungi, or human). For example, a bioinformatician that understands gene expression profiling may not necessarily know how to predict protein structure or a cell’s metabolic activity, and the tools used for microbial DNA may differ from that of human DNA. Furthermore, bioinformaticians will be more familiar with wet laboratory techniques, others with mathematics or statistics, and others with computer science or informatics. It will be up to the PHL to determine the type of bioinformatician will be the best fit for the laboratory.  

![](https://github.com/StaPH-B/BI_Implementation_Guide/blob/master/figures/Figure6_BITypes/Birney_diamonds_and_whiskers.png)
<sub>Figure 6. Different types of bioinformaticians. Provided by Ewan Birney of EMBL-EBI at ftp://ftp.ebi.ac.uk/pub/training/2018/Bioinformatics_for_Core_Facilities_Managers/Day_2/Ewan_Birney_data_challenges.</sub>  

How can a PHL determine what type of bioinformatician to hire? Bioinformatics is an interdisciplinary field, where bioinformaticians are often a “jack-of-many-trades”, but “master of none”. A PHL can safely assume that a bioinformatician knows how to analyze large biological datasets (as in Step 3 of Figure 4), but should screen for the bioinformatician’s specialty. In contrast, a PHL cannot assume that the bioinformatician can independently generate project ideas, set up compute infrastructure, or develop production level pipelines (as in Steps 1, 2, or 4 of **Figure 4**). Some bioinformaticians with wet laboratory training or biological backgrounds will be better at communicating with the laboratory and epidemiology divisions (Step 1, **Figure 4**), whereas a bioinformatician with a computer science or information technology background will be better at choosing and setting up compute infrastructure (Step 2, Figure 4). Listed below are skills bioinformaticians may need to work in a public health setting, but not necessarily have. If they do not have these skills, the laboratory should hire or identify support staff (columns 3 or 4) that can help achieve the project tasks and objectives (**Table 1**).

<table>
  <tbody>
    <tr>
      <th>Skills</th>
      <th>Example Tasks</th>
      <th>Other Professionals</th>
    </tr>
    <tr>
      <td valign="top">Laboratory or clinical knowledge</td>
      <td valign="top">
        <ul>
          <li>Skills
            <ul>
              <li>Perform library preparation and/or sequencing</li>
              <li>Writing standard operating protocols (SOPs) or grants</li>
              <li>Designing experiments</li>
            </ul>
          </li>
          <li>Goals
            <ul>
              <li>Help identify project goals, reagent needs (Step 1)</li>
      </td>
      <td valign="top">Bacteriologists, scientist, clinicians, epidemiologists</td>
    </tr>
    <tr>
      <td valign="top">Network administration</td>
      <td valign="top">
        <ul>
          <li>Skills
            <ul>
              <li>Maintain firewalls, as well as wired and wireless devices. Controls traffic into and out of the network.</li>
            </ul>
          </li>
          <li>Goals
            <ul>
              <li>Set up separate network for bioinformatics (Step 2)</li>
              <li>Determine best practices for secure data transfer within and between institutions. (Step 2)</li>
      </td>
      <td valign="top">Network administrator, computer scientist</td>
    </tr>
    <tr>
      <td valign="top">System administration</td>
      <td valign="top">
        <ul>
          <li>Skills
            <ul>
              <li>Maintain storage, shared directories, software, and virtual machines.</li>
            </ul>
          </li>
          <li>Goals
            <ul>
              <li>Maintain and update Linux servers (Step 4)</li>
              <li>Run a Galaxy production instance (Step 4)</li>
      </td>
      <td valign="top">System administrator</td>
    </tr>
    <tr>
      <td valign="top">Database management</td>
      <td valign="top">
        <ul>
          <li>Skills
            <ul>
              <li>Creating database applications, determining how data is secured, stored, and queried.</li>
            </ul>
          </li>
          <li>Goals
            <ul>
              <li>Organize and integrate sequencing information into LIMS. (Step 4)</li>
              <li>Create database for querying sequencing samples for CLIA (Step 4)</li>
      </td>
      <td valign="top">Data architects, database administrator</td>
    </tr>
    <tr>
      <td valign="top">Software development / engineering</td>
      <td valign="top">
        <ul>
          <li>Skills
            <ul>
              <li>Package bioinformatics pipelines into software</li>
              <li>Help test, refine, and maintain software</li>
            </ul>
          </li>
          <li>Goals
            <ul>
              <li>Package and update bioinformatics pipelines so they are scalable and reproducible (Step 4)</li>
      </td>
      <td valign="top">Software engineers, software developers</td>  
    </tr>
  </tbody>
</table>

<sub>**Table 1**. Skills and other professionals a bioinformatician may need. Since bioinformatics is an interdisciplinary field, bioinformaticians may have a range of skills ranging from laboratory experience to database management. When collaborating or hiring, laboratories should assess what skills they may need for their project goals (column 2). If the bioinformatician does not have these skills, they may have to collaborate with other professionals (titles in column 3).</sub>

# Step 2: Setting up compute infrastructure  
If the public health laboratory decides to hire a bioinformatician, they should have in place or be ready to obtain compute infrastructure, which includes i) computer(s) with enough power, ii) a network with appropriate speeds, iii) adequate storage space for data, and iv) a data policy. If the bioinformatician needs IT support (**Table 1**), they should have the needed contacts. 

<table>
  <tbody>
    <tr>
      <th>Need to Obtain</th>
      <th>Purpose(s)</th>
    </tr>
    <tr>
      <td valign="top">Computer(s)</td>
      <td valign="top">
        <ul>
          <li>Run bioinformatics analyses</li>
        </ul>
      </td>
    </tr>
      <td valign="top">Network with appropriate speeds</td>
      <td valign="top">
        <ul>
          <li>Download/upload data from public databases (NCBI) and collaborators</li>
          <li>Move data between sequencers and compute engine</li>
        </ul>
      </td>
    <tr>
      <td valign="top">Data policy</td>
      <td valign="top">
        <ul>
          <li>Governs the safety and security of data by determining:
            <ul>
              <li>How sequencing and metadata are separated within the state</li>
              <li>What sequences or metadata are uploaded to public databases in NCBI, or used in research</li>
              <li>Material transfer agreements (MTA) or sequencing transfers with external partners</li>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td valign="top">Personnel</td>
      <td valign="top">
        <ul>
          <li>Depending on the skills the bioinformatician has (outlined in Table 1), s/he may need to work with laboratory staff, epidemiologists, and IT.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<sub>**Table 2**. General set up requirements for in-house bioinformatics analyses.</sub>  

A bioinformatician will need compute solutions for analyses and storage. A minimal computer will ideally have a 64-bit Linux operating system (OS) with at least 16 GB of RAM{28820135}. However, the amount of RAM will depend on the i) quantity of data and ii) type of analyses. For example, assembly of sequencing reads into genomes is much more computationally intensive than alignment of reads to genomes. Storage will depend both on the rate that data is generated as well as the number of databases stored. Both the compute engine and storage can either be bought or rented: the former involves buying the physical machine and setting it up in-house, while the latter may involve i) collaborating with a university or institution and using their compute cluster, or ii) purchasing cloud services. The former gives the PHL complete control over the machine and data, but will require IT support for machine maintenance, security, and networking (see below). In contrast, the latter usually comes with dedicated IT staff. In both cases, the PHL will have to write a data policy, in order to determine what data is allowed on the compute machine (whether it is internal or external), as well as how sequencing data and metadata are separated.  

Network speeds should be at minimum 10 Mbps, but preferably 100 Mbps to 1 Gbps (BioNumerics 7.6 Training, July 2018). Increased speeds help with i) transferring sequence data from the sequencer to the compute engine, and ii) transferring data from the World Wide Web onto the compute engine. The former matters regardless where the compute engine is; the latter matters much less if the compute engine is part of the cloud.  

The are different challenges to buying versus renting compute solutions. Buying the compute hardware will require significant support from IT, and the physical components (for both computers and networks) may need to be upgraded every few years. As an example, the Broad Institute maintained their own compute cluster for many years, but finally ran out of both power and space for the machines and data storage. Their solution was to move to and pay for cloud services (personal communication with Danny Park). In contrast, the most difficult part of “renting” compute hardware is drawing service contracts between the state and the institution. For example, the Minnesota State Public Health Laboratory utilizes the compute cluster at the Minnesota SuperComputing Institute (MSI); the contract took about 6 months to negotiate. In contrast, Colorado Department of Public Health and Environment (CDPHE) utilized Google Compute Engine, since the state had a pre-existing contract with Google. 

The most general cloud options include Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Engine. In addition, there are multiple other services that use these cloud options to provide more specialized services, including BaseSpace and DNA Nexus. The advantage to the latter is that they may already have created contracts with AWS, Microsoft, or Google to ensure that their cloud environment is HIPAA or code of federal regulations (CFR) compliant.



