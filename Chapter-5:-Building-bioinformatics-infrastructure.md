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

<sub>**Table 2. General set up requirements for in-house bioinformatics analyses.**</sub>  

A bioinformatician will need compute solutions for analyses and storage. A minimal computer will ideally have a 64-bit Linux operating system (OS) with at least 16 GB of RAM ([Oakeson, Wagner, Mendenhall, Rohrwasser, & Atkinson-Dunn, 2017](https://www.ncbi.nlm.nih.gov/pubmed/?term=28820135)). Danny Park (of the Sabeti Lab), he begins explorational analyses with (on Google Cloud) with the n1-standard-2 machine, which consists of 2 cores and 7.5 GB of RAM (personal communication). Generally, the speed and power of the computer depends on:

1. Random access memory (RAM)
2. Number of computer processing units (CPUs)
  a. Processor speed and memory cache of each CPU
  b. Note on terminology: Sometimes there is confusion between the terms “socket”, “CPU”, “core”, and “threads”. A computer can have multiple sockets, each of which can hold multiple “CPUs”. A single CPU may have multiple cores, and a single core may have multiple threads (if hyperthreading is enabled). 
3. System bus 
  a. Determines how quickly can communicate with other computer components
4. Hard drive
  a. The larger and less complicated the drive, the faster the computer will be

This information above was summarized from the article, “[What determines the speed and power of a PC?](https://smallbusiness.chron.com/determines-speed-power-pc-70935.html)” As an example, the CLC Genomics Workbench [recommends](https://www.qiagenbioinformatics.com/system-requirements/) 4 GB of RAM, with an Intel or AMD CPU. However, there are special requirements for read mapping, with 8 GB of RAM being recommended for human reads, and different requirements for de novo assembly. Specifically for _E. coli_, the white paper states that peak memory was 129 MB, but 8 cores/CPUs were used.  

As illustrated above, the technical specifications of the computer needed will depend on the i) quantity of data and ii) type of analyses. Assembly of sequencing reads into genomes is much more computationally intensive than alignment of reads to genomes. Storage will depend both on the rate that data is generated as well as the number of databases stored. Both the compute engine and storage can either be bought or rented: the former involves 1) buying the physical machine and setting it up in-house, while the latter may involve 2) purchasing cloud services or 3) collaborating with a university or institution and using their compute cluster (see section, “Three approaches for obtaining compute infrastructure”). In both cases, the PHL will have to write a data policy, in order to determine what data is allowed on the compute machine (whether it is internal or external), as well as how sequencing data and metadata are separated.  
 
Network speeds should be at minimum 10 Mbps, but preferably 100 Mbps to 1 Gbps (BioNumerics 7.6 Training, July 2018). Increased speeds help with i) transferring sequence data from the sequencer to the compute engine, and ii) transferring data from the World Wide Web onto the compute engine. The former matters regardless where the compute engine is; the latter matters much less if the compute engine is part of the cloud.  

## Three approaches for obtaining compute infrastructure
So far, most states have taken 3 approaches, which includes:
1. Purchasing in-house computer and network hardware
2. Utilizing cloud services 
3. Collaborating with another institution, such as a university or institute  

Each has its own pros and cons, as listed below:
<table>
  <tbody>
    <tr>
      <th></th>
      <th>1. In-House Compute</th>
      <th>2. Cloud Services</th>
      <th>3. Collaborating with another institution</th>
    </tr>
    <tr>
      <td valign="top">General Process</td>
      <td valign="top">An in-house compute system should include the compute engines (for analyses), storage (for data), and the network that connects all the components (to the MiSeq and World Wide Web). The state will need to purchase and maintain these parts.</td>
      <td valign="top">Utilizing cloud services involves creating a service contract between the company (Google, Amazon, Microsoft) and the state. In exchange, the state has access to servers run by the company.</td>
      <td valign="top">Collaboration also involves creating a contract between the institution and state. In exchange, the state can use the institution’s compute cluster. </td>
    </tr>
    <tr>
      <td valign="top">Pros</td>
      <td valign="top">
        <ul>
          <li>Complete control over security and data policies, as well as machine maintenance</li>
        </ul>
      </td>
      <td valign="top">
        <ul>
          <li>Access to “unlimited” compute resources as long as willing or able to pay for them</li>
          <li>Compute and network maintenance is outsourced to company</li>
          <li>Easy to deploy or share compute environments with collaborators</li>
        </ul>
      </td>
      <td valign="top">
        <ul>
          <li>Access to a compute cluster (rather than a single machine)</li>
          <li>Compute and network maintenance is outsourced to institution</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td valign="top">Cons</td>
      <td valign="top">
        <ul>
          <li>Will need IT staff for system and network administration to maintain the compute infrastructure</li>
          <li>May need to update compute or storage as more data is generated</li>
        </ul>
      </td>
      <td valign="top">
        <ul>
          <li>Difficult to convince state personnel and/or IT to approve of cloud services</li>
          <li>May be more expensive with heavy usage, since costs are calculated by machine power and time</li>
        </ul>
      </td>
      <td valign="top">
        <ul>
          <li>Security and data policies are dictated by institution</li>
          <li>Need to determine life of compute cluster</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td valign="top">Life of System</td>
      <td valign="top">Depends on what is purchased</td>
      <td valign="top">Likely no limit for life of system (as long as the companies continue to exist)</td>
      <td valign="top">Depends on the institution or university (for eg., Broad has begun deprecating their compute cluster, while Harvard has maintained theirs since 2007).</td>
    </tr>
    <tr>
      <td valign="top">Costs</td>
      <td valign="top">
        <ul>
          <li>Personnel</li>
            <ul>
              <li>System administrator</li>
              <li>Network administrator</li>
              <li>Bioinformatician</li>
            </ul>
          <li>Equipment</li>
            <ul>
              <li>Server (computers)</li>
              <li>Tape backup + tapes</li>
              <li>Network (if need a new one)</li>
                <ul>
                  <li>Firewall</li>
                  <li>Switches</li>
                  <li>Cables</li>
                </ul>
            </ul>
          <li>Internet</li>
          <li>Storage</li>
        </ul>
      </td>
      <td valign="top">
        <ul>
          <li>Personnel</li>
            <ul>
              <li>Bioinformatician</li>
            </ul>
          <li>Equipment</li>
            <ul>
              <li>Standard computer</li>
              <li>Compute time (on cloud)</li>
              <li>Network (if need a new one)</li>
              <li>Storage (in-house, if not on cloud)</li>
            </ul>
          <li>Software</li>
            <ul>
              <li>API for cloud services</li>
              <li>SSH client</li>
            </ul>
        </ul>
      </td>
      <td valign="top">
        <ul>
          <li>Personnel</li>
            <ul>
              <li>Bioinformatician</li>
              <li>A contact with the institution</li>
            </ul>
          <li>Equipment</li>
            <ul>
              <li>Fee for using the compute cluster</li>
              <li>Network (if need a new one)</li>
              <li>Storage (in-house or with cluster)</li>
            </ul>
          <li>Software</li>
            <ul>
              <li>VPN</li>
              <li>SSH client</li>
            </ul>
        </ul>
      </td>
    </tr>
  </tbody>
</table>
        
The are different challenges to buying versus renting compute solutions. Buying the compute hardware will give the PHL complete control over their system. However, the physical components (for both computers and networks) may need to be upgraded every few years. As an example, the Broad Institute maintained their own compute cluster for many years, but finally ran out of both power and space for the machines and data storage. Their solution was to move to and pay for cloud services (personal communication with Danny Park). Furthermore, it should be noted that even though the laboratory is using the compute machines, it will be state IT that “owns” the machines. Maintaining the machines and associated network(s) will require significant support from IT, and they will be essential to setting up the computers, network, and security policies unless the state chooses to outsource to another IT team.   

In contrast, the most difficult part of “renting” compute hardware is drawing service contracts between the state and the institution. For example, the Minnesota State Public Health Laboratory utilizes the compute cluster at the Minnesota SuperComputing Institute (MSI); the contract took about 6 months to negotiate. Colorado Department of Public Health and Environment (CDPHE) utilizes Google Compute Engine, since the state had a pre-existing contract with Google.  

The most general cloud options include Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Engine. In addition, there are multiple other services that use these cloud options to provide more specialized services, including BaseSpace and DNA Nexus. The advantage to the latter is that they may already have created contracts with AWS, Microsoft, or Google to ensure that their cloud environment is HIPAA or code of federal regulations (CFR) compliant.  