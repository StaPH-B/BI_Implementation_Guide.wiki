MA State Laboratory, in partnership with the Broad Institute of MIT and Harvard, hosted a series of 6 calls with the Northeast Environmental and Public Health Laboratory Directors (NEEPHLD). As of 2017, NEEPHLD consists of the states CT, MA, ME, NH, NY, RI, VT, NYC, and NJ{citation}. The calls were funded by a CDC ELC grant, and discussed bioinformatics topics relevant to application of NGS within public health laboratories, including:

* April 10, 2018 – Overview of State Infrastructure
* April 24, 2018 – Network Architecture
* May 8, 2018 – Continuation of Network Architecture
* May 29, 2018 – Introduction to DNA Nexus
* June 5, 2018 – Introduction to Cloud Computing
* June 19, 2018 – Wrap Up

![](https://github.com/StaPH-B/BI_Implementation_Guide/blob/master/figures/Figure2_Implementation/Figure2_Implementation.png)
<sub>**Figure 2.** Implementation of bioinformatics in a public health laboratory. A. Public health laboratories (PHL) receive samples from multiple institutions, including sentinel labs, homes, shops, and restaurants. Samples are then processed by the laboratory, and results are analyzed by epidemiologists to determine if any public health action is needed. B. In contrast, samples designated for sequencing would need to be processed through bioinformatics pipelines before being summarized for epidemiologists. IT would need to provide support to all three groups for secure reporting. C. One example of the workflow in B) is through PulseNet. Laboratories sequence the sample (and run PFGE), sequences are sent to CDC for bioinformatics analyses, and returned to epidemiologists in the format of dendograms.</sub>

Of the 9 states in the NEEPHLD consortium, 7 states participated in at least 1 of the NEEPHLD bioinformatics calls. Call participants included laboratory supervisors, bioinformaticians, IT staff, and directors. We found that all 7 states had MiSeq sequencing capability, and participated in CDC programs such as PulseNet, National Antimicrobial Resistance Monitoring System (NARMS), Global Health Outbreak and Surveillance Technology (GHOST), and CaliciNet. States involved in PulseNet had laboratory staff that could both process samples and perform bioinformatics analyses through BioNumerics versions 6 and 7. Other popular graphical user interfaces (GUI) for bioinformatics included the CLC Genomics Workbench (CT, MA, ME), as well as Geneious and Galaxy (both at NY). 4 states had dedicated bioinformatics staff.  

Regarding network architecture and data policies, most states have 1) 1 major state network with their MiSeqs on a separate network, and 2) no formal data policy. The former practice is done for security purposes, specifically to avoid passing viruses or malware onto the main state network, which contains protected health information (PHI). The prioritization of security by state IT departments makes it difficult to utilize cloud-based services such as BaseSpace, which is the PulseNet program’s recommended method for transferring sequencing files to the CDC. Still, most states have been able to utilize BaseSpace, with 2 exceptions, both of which are currently in negotiations with IT. 1 state reported issues with network speeds. On the issue of data policy, all states agreed that PHI should be separated from sequencing data. Wadsworth has considered removing human reads from their sequencing runs. For data storage, most states continuously save all run files, while two states save only fastq files. The Broad Institute recommends saving the entire run for maximum reproducibility.    

Generally, the top issues reported by the New England states included:
<table>
  <tbody>
    <tr>
      <th>Issues</th>
      <th>Potential Solutions</th>
    </tr>
    <tr>
      <td valign="top">
        <ul>
          <li>Negotiating with IT for:
            <ul>
              <li>Cloud-based storage and analyses</li>
              <li>Writing standard operating protocols (SOPs) or grants</li>
              <li>MiSeq networking</li>
              <li>Data policies</li>
              <li>Linux support</li>
            </ul>
          </li>
        </ul>
      </td>
      <td valign="top">
        <ul>
          <li>State IT staff are not trained in Linux, and centralized IT departments may not have the specialized knowledge needed to support a public health department.
            <ul>
              <li>Incentivize IT staff by paying for and sending them to trainings </li>
              <li>Hire all consultants</li>
            </ul>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td valign="top">Funding and procurement for sequencing</td>
      <td valign="top"></td>
    </tr>
    <tr>
      <td valign="top">Lack of bioinformatics expertise and staff</td>
      <td valign="top">
        <ul>
          <li>Most states want push button solutions, which may involve:
            <ul>
              <li>Attending trainings for commercial or open-source software. The former includes CLC Genomics Workbench, Geneious, DNA Nexus, or BaseSpace; the latter includes Galaxy or RStudio (with BioConductor).</li>
              <li>Most pipelines released by the CDC and APHL-AIMS cloud are considered push button solutions.</li>
            </ul>
         </li>
         <li>For bioinformatics expertise, state and CDC bioinformaticians could volunteer as consultants.</li>
         <li>For hiring and managing bioinformaticians, EMBL-EBI now offers courses for “Bioinformatics for Core Facility Managers” and “Bioinformatics for Principal Investigators”.</li>
        </ul> 
      </td>
    </tr>
    <tr>
      <td valign="top">Accurate reporting of data to epidemiologists and physicians</td>
      <td valign="top></td>
    </tr>
  </tbody>
</table>


Solving these issues will make it possible to sequence and analyze data more efficiently. NY Wadsworth is an outlier in that most of these issues have been solved: their concerns lie in i) reporting data accurately to epidemiologists and physicians, and ii) pushing for improved surveillance at the national level. The latter would likely require i) better maintenance and generation of reference databases and ii) standardization of sample preparation and bioinformatics pipelines at both the state and federal levels.
