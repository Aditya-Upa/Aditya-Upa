# Aditya Upadhyay

PhD researcher in computational genomics at CSIR-Indian Institute of Chemical Biology, Kolkata (AcSIR).
I write software that gets genome data into databases and onto the web, and I build machine-learning
models for designing proteins and peptides.

[ORCID](https://orcid.org/0000-0001-9829-5115) · [Google Scholar](https://scholar.google.com/citations?user=IdtJWPgAAAAJ)

Most of my code lives in our lab's organization, [computational-genomics-lab](https://github.com/computational-genomics-lab).
I am its most active committer, with 587 of the 1,652 commits in its public repositories, more than
twice the next contributor (December 2026).

## Selected work

### Genome databases and portals

#### [cgload](https://github.com/computational-genomics-lab/cgload)
Python · lead developer, all 139 commits

Loads genome assemblies and their annotations (GFF3, GenBank, eggNOG-mapper, InterProScan) into SQLite
or PostgreSQL in one transaction, and checks every stored feature against an independent count of the
input files. One command then serves the database as a genome portal with search, a genome browser and
BLAST. Live demo with 30 RefSeq genomes at [cgload.eumicrobedb.org](http://cgload.eumicrobedb.org);
archived on Zenodo as [10.5281/zenodo.24683469](https://doi.org/10.5281/zenodo.24683469).

#### [galEupy](https://github.com/computational-genomics-lab/galEupy)
Python · 171 of 193 commits

Batch-loads genomes (FASTA, GFF, eggNOG-mapper annotations) into MySQL and sets up the lab's genome web
application on top of it.

#### [P_melonis_web_app](https://github.com/computational-genomics-lab/P_melonis_web_app)
Next.js, MySQL · all 96 commits

Genome portal for three *Phytophthora melonis* strains, with JBrowse, BLAST, EMBOSS tools, pairwise
alignment, and gene search by name, location, COG, KEGG and Pfam.

### Machine learning for protein and peptide design

#### [hybrid-peptide-CDSPO](https://github.com/computational-genomics-lab/hybrid-peptide-CDSPO)
PyTorch · all 35 commits

Two methods for peptide bioactivity models: negative training sets built from measured inactivity
instead of missing annotations, and a cross-classifier control that tests whether a classifier learned
the intended activity. Applied to a conditional VAE that generates peptides meant to be both
antimicrobial and cell-penetrating, the control showed that the antimicrobial objective was not
constraining the output.

#### [Protein_stability_prediction](https://github.com/computational-genomics-lab/Protein_stability_prediction)
Python · all 37 commits

A conditional VAE with a CNN stability predictor that generates fungal cellulase sequences. Candidates
from the first round were expressed and assayed in the lab, and the two active ones anchor the second
round of generation. Data and models are on Zenodo:
[10.5281/zenodo.20594473](https://doi.org/10.5281/zenodo.20594473).

### Smaller tools and analyses

- [RIS_downloader](https://github.com/computational-genomics-lab/RIS_downloader) turns a reference list
  into RIS records checked against Crossref, DataCite, OpenAlex, Europe PMC, GitHub and the cited pages.
- [overlapping_genes](https://github.com/Aditya-Upa/overlapping_genes) looks at exact 4-nt gene overlaps
  across prokaryotic genomes and how stable they are between substrains.
- [scripts-for-SSR-project](https://github.com/computational-genomics-lab/scripts-for-SSR-project) holds
  the Perl, Python, R and shell scripts of the lab's SSR project (74 of its 84 commits are mine).
- [Machine_Learning_Nostoc](https://github.com/computational-genomics-lab/Machine_Learning_Nostoc) has
  CNN, RNN, SVM and logistic-regression classifiers for promoter sequences in *Nostoc sphaeroides*.

## Tools I work with

Python (pandas, scikit-learn, PyTorch), R, Perl, JavaScript (Next.js, React), PostgreSQL, MySQL, SQLite,
BLAST+ and Linux.

## Outside the lab

Computers, music and grappling.

## Contact

- E-mail: aditya.upadhyay@csiriicb.res.in
- ORCID: [0000-0001-9829-5115](https://orcid.org/0000-0001-9829-5115)
- Google Scholar: [Aditya Upadhyay](https://scholar.google.com/citations?user=IdtJWPgAAAAJ)
- ResearchGate: [Aditya-Upadhyay-16](https://www.researchgate.net/profile/Aditya-Upadhyay-16)
- LinkedIn: [aditya-upadhyay-b0a3631ba](https://www.linkedin.com/in/aditya-upadhyay-b0a3631ba/)
