---
title: "2026-27 Guidance for Next Generation Sequencing of Influenza Virus Genomes"
categories:
  - laboratory
summary: >-
  CDC guidance to U.S. laboratories performing next generation sequencing of
  influenza virus genomes during the 2026-27 season, covering genome sequence
  quality metrics, influenza virus naming, and sequence submission to public
  databases (NCBI GenBank, SRA, BioProjects, and GISAID).
tags:
  - influenza
  - sequencing
  - ngs
  - guidance
authors:
  - "CDC Influenza Division"
revision: "2026-27 Season"
parent_resource: "epidemiology/2026-2027-influenza-season-surveillance-guidance"
supersedes: ""
superseded_by: ""
archived: false
---

This page reproduces Appendix 6 of the [2026-27 Influenza Season Surveillance Guidance]({{ '/resources/epidemiology/2026-2027-influenza-season-surveillance-guidance/' | relative_url }}) ([PDF]({{ '/docs/epidemiology/2026-2027-influenza-season-surveillance-guidance.pdf' | relative_url }})).


## 1. Influenza Genome Sequence Quality

These recommendations assume that raw sequence reads have been produced on either Illumina or Oxford Nanopore Technologies using CDC's [Multi-segment Reverse Transcription PCR protocol]({{ '/resources/laboratory/m-rtpcr-influenza-a-b/' | relative_url }}).

Every batch of PCR should include a no-template reaction to serve as a negative control, which is carried through library preparation and barcoding. After sequencing, if a negative control has >= 1000 reads and 1% of those reads match influenza, that is considered a failed negative, and you must go back to PCR and generate cleaner amplicons.

Influenza viruses, type A and B, are the primary viruses causing seasonal epidemics. These types are genetically distinct and do not reassort gene segments. Within the A type, highly divergent subtypes exist with nomenclature based on the hemagglutinin (HA) gene segment. On average, influenza generates a mutation with each replication, leading to the high level of genetic diversity observed. Standard reference-based alignment of raw sequence reads against a reference genetically distant from the sequenced specimen can lead to assembly errors which could mask real variants or create false variants. Assembly pipelines which use "reference-filling" for areas with low read coverage could yield artificial gene segment mutations or viral genomes. For these reasons, CDC recommends using an assembler which does not use "reference-filling", such as the [Iterative Refinement Meta Assembler (IRMA)]({{ '/resources/software/irma/' | relative_url }}) to assemble reads and call a consensus genome. IRMA also generates an amended consensus, that calls the IUPAC code for an ambiguous base-call when a minor allele is >= 20% frequency and meets minimum coverage. Calling a mixed base adds information to a single consensus sequence by reflecting a site under active selection within a single infection.

Following consensus sequence generation with an assembly method that can handle influenza viruses' high variability, additional sequence checks can be performed to assure accuracy. These quality checks include minimum per-base and median coverages, minimum reference length assembled, frame-shift detection and maximum number of minor variants detected per gene segment. In high quality influenza sequences, CDC observes <= 5 minor variants with allele frequencies >= 5% per gene segment. Higher counts can indicate sample contamination or co-infection with more than one influenza virus, either of which lead to erroneous consensus calling.

CDC provides a genome assembly and QC pipeline called [Mira]({{ '/resources/software/mira/' | relative_url }}), which can be installed locally and operated through a graphical interface. For laboratories with a bioinformatician, consider running the command-line version: [Mira-nf]({{ '/resources/software/mira-nf/' | relative_url }}). Mira runs IRMA on demultiplexed fastqs from Illumina or Oxford Nanopore Technologies sequencers to generate an amended consensus, translates the nucleic acid sequences into the multiple open reading frames' amino acid sequences, and then automatically flags sequences that do not meet CDC quality metrics (outlined in [Table 3](#table-3)).

### Table 3. CDC Influenza Genome Assembly Quality Metrics
{: #table-3}

| Metric | Illumina | Oxford Nanopore |
|---|---|---|
| Negative control | <1% reads matching flu and <1000 reads matching flu | <1% reads matching flu |
| Read length | >= 125 bp (150 cycle chemistry) | >= 150 bp |
| Insertion frequency for consensus incorporation | >= 25% | >= 75% |
| Deletion frequency for consensus incorporation | >= 60% | >= 75% |
| Minimum depth to call single base | >= 30x | >= 50x |
| Minimum _median_ depth across each segment | >= 100x | >= 50x |
| Minimum mean base quality score per read | >= 30 | >= 10 |
| Maximum count minor alleles >= 5% frequency | 10 | 10 |
| Minimum reference length coverage | >= 90% | >= 90% |
| No premature stop codons | True | True |

## 2. Influenza virus naming

CDC follows an internationally accepted naming convention strategy for influenza viruses. This guidance states that all strain names include:

- Virus type (A, B, C)
- Host of origin, if not human (duck, chicken, seal, horse, etc.)
- Geographical origin
  - This can be country, state, province, or city. The most discrete location decreases the likelihood of name duplication. For viruses collected in the U.S., CDC uses the state or territory.
  {: style="list-style-type: circle"}
- Strain number
  - This has typically been a left-zero-padded-integer of varying lengths but can include other information.
  {: style="list-style-type: circle"}
- Year collected
  - This is the year that the sample was taken from the patient.
  {: style="list-style-type: circle"}
- For influenza A viruses, the virus subtype (HA and NA description) is provided in parenthesis, i.e. (H1N1) or (H3N2)
  - Human viruses from the HA lineage responsible for the 2009 H1N1 pandemic have "pdm09" after their subtype.
  - Human strains with known source of infection from an animal host like swine are considered variants and a 'v' is added to the name, such as (H3N2)v.
  {: style="list-style-type: circle"}

*Example strain name of human seasonal virus*: **A/Wisconsin/67/2022 (H1N1)pdm09**

| Virus Type | Geographical Origin | Strain Number | Year Isolated | Virus Subtype |
|---|---|---|---|---|
| A | Wisconsin | 67 | 2022 | (H1N1)pdm09 |

*Example strain name of swine virus*: **A/swine/Iowa/AO2636612/2022 (H3N2)**

| Virus Type | Host | Geographical Origin | Strain Number | Year Isolated | Virus Subtype |
|---|---|---|---|---|---|
| A | swine | Iowa | AO2636612 | 2022 | (H3N2) |

Additional details for the strain number field:

- Each lab performing sequencing should create a lab identifier that includes the two-letter code for the state followed by the characters to represent their institute, such as PHL (Public Health Laboratory) or SPHL (State Public Health Laboratory).
- This code will be the first part of the strain number, followed by a hyphen (-) and then a 4-digit number. The 4-digit number should be associated with your laboratory identifier for that specimen and not include personally identifiable information. A key exists at the PHL that contains the metadata for that submission tied to the strain number field. CDC may contact your laboratory if they observe that this genome has significant or novel characteristics and will request sharing of the sample material and/or further epidemiological details. Maintaining this datalink internally in your laboratory is critical for public health responses.
  - The lab identifier must be as short as possible. Downstream analysis applications may truncate characters when used as identifiers in sequence analysis.
  - Notify CDC of the convention they will use for your naming by emailing [idseqsupport@cdc.gov](mailto:idseqsupport@cdc.gov).
    - Example: A/Wisconsin/WISPHL-0023/2024
    {: style="list-style-type: square"}
  {: style="list-style-type: circle"}

*Considerations for the surveillance efforts put in place by the CDC:*

- Specimens arriving through the NIRCs or directly submitted to CDC without a strain designation are assigned a strain number, sequentially, in the order that they are received. This *does not include* information about the submitting laboratory.
  - As an example, the first sample received in the year 2025 by CDC through their established network from Wisconsin would be named "A/Wisconsin/01/2025".
  - Sequences from NIRC in-state or ISCs are assigned strain designations with either "NIRC-IS" or "ISC" added to the strain number fields such as "A/Wisconsin/NIRC-IS-1078/2024".
  {: style="list-style-type: circle"}
- PHLs that are sequencing and submitting the resulting consensus sequences to a public database should not send that same specimen to the CDC or their NIRC to meet their submission goals.
- A PHL that has sent a specimen to CDC should not submit that sequence data to the sequence databases, as it is impossible to identify duplications based on the strain name alone.
  - Example scenario:<br>
    *Georgia submits to the NIRC according to CDC submission guidelines but wants to sequence additional/different specimens above those guidelines and submit them to one of the public databases. These submissions that are not sent to the NIRCS or CDC could be named as below.*<br>
    A/Georgia/GAPHL-4216/2023<br>
    A/Georgia/GAPHL-4217/2023<br>
    A/Georgia/GAPHL-4219/2023
  {: style="list-style-type: circle"}
- A key should be kept at the PHL that contains the metadata for their submissions tied to the strain number field. None of these specimens should be sent to the NIRC or CDC, as they will also be sequenced, and we do not want duplication in any of the databases.

## 3. Sequence submission to public databases

It is recommended that U.S laboratories submit influenza genome consensus sequences which meet the QC standards described in this document to both NCBI's GenBank and GISAID repositories. It is critical to distinguish between surveillance samples and those from outbreaks or research collections. Surveillance samples should represent random sampling of influenza positive samples derived from networks established to meet CDC right-size guidance. It is recommended that surveillance as the sample strategy be included in the meta data for these specimens.

### NCBI Bioprojects

When submitting to NCBI, you should first create Bioprojects for your laboratory for each seasonal influenza subtype (H1, H3, B-vic). When you create your Bioprojects, you will be asked if they should be linked with an Umbrella Bioproject. Please link your institution's Bioprojects to the following Umbrella Bioprojects, based on identified subtype:

| Influenza subtype | Bioproject name | Bioproject Accession |
|---|---|---|
| B – vic | United States Genomic Surveillance - Influenza B-vic | [PRJNA998891](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA998891){:target="_blank" rel="noopener noreferrer"} |
| A – H3 | United States Genomic Surveillance - Influenza H3 | [PRJNA998890](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA998890){:target="_blank" rel="noopener noreferrer"} |
| A – H1 | United States Genomic Surveillance - Influenza H1 | [PRJNA998889](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA998889){:target="_blank" rel="noopener noreferrer"} |

**Influenza sequence data to be linked to these CDC Umbrella Bioprojects must be obtained from surveillance samples, representing random sampling.** The Umbrella Bioprojects are for baseline surveillance, and PHLs should **not** link non-surveillance sequence data (e.g., outbreak investigations, special studies).

> **See also:** [CDC Influenza Division's NCBI BioProjects]({{ '/resources/datasets/cdc-influenza-bioprojects/' | relative_url }}) for the full list of CDC influenza BioProjects.

### NCBI Sequence Read Archive

It is also useful to submit fastq data to SRA to provide the global research and surveillance community access to read-level sequence data. CDC recommends that you only submit sequence reads which match to influenza and request that NCBI-SRA perform human read scrubbing on your submission. This request must be done by email. When using IRMA, raw reads matching influenza are available in IRMA's output at:

```text
<sample-id>/intermediate/4-ASSEMBLE_SSW/reads.tar.gz
```

When using Mira, it will automatically remove unneeded intermediate files that IRMA produces and zip up the remaining files that include logs, plurality consensus fastas, iteration-round-1 (F1) bam files and the influenza matched reads. You will need to unzip this archive in Mira's run folder on the command line:

```bash
tar -xzf irma_allconsensus_bam.tar.gz

# The raw influenza matching reads per sample can now be found as above in:
IRMA/<sample-id>/intermediate/4-ASSEMBLE_SSW/reads.tar.gz
```

### Metadata

Sample metadata is critical in analyzing sequence data. Without certain pieces of metadata, the sequence will not be included in CDC-based analyses for situational awareness and vaccine strain selection recommendations to the WHO.

**Required**:

- Strain name
- Subtype
- Collection location
- Collection date
- Host
- Segment ID per segment
  - HA
  - NA
  - PB2
  - PB1
  - PA
  - NP
  - M
  - NS
  {: style="list-style-type: circle"}
- Originating lab ID (GISAID)
- Authors

**Strongly recommended:**

- Assembly methods
  - If using Mira, please write that with the version number, i.e. "Mira v1.1.3". Otherwise, please provide as much detail as possible for all bioinformatic tools used.
  - In GISAID, the most common assembly methods are available in a drop-down field of the submission template. This data could also be added in the "Notes" field.
  - This can be added to SRA and linked to other NCBI records or in GenBank as a structured comment.
  {: style="list-style-type: circle"}
- Sequencing platform
  - Illumina, Oxford Nanopore, etc.
  - This can be added to SRA and linked to other NCBI records or in GenBank as a structured comment.
  {: style="list-style-type: circle"}

### SeqSender

CDC provides a command line tool called [SeqSender]({{ '/resources/software/seqsender/' | relative_url }}) that prepares submissions of sequences, metadata, and sequence reads for NCBI's GenBank, Biosample and SRA in a single operation.
