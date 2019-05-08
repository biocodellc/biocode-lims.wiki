Welcome to the home of the Biocode LIMS (Laboratory Information Management) Software. The Biocode LIMS software operates as a plugin to the [Geneious software](https://www.geneious.com/) and comprises everything you need to manage your lab and sequence analysis workflows. This wiki serves both as a repository for the plugins themselves (with release notes and links to downloads), and an extensive online manual. You can download the plugin by following the Getting Started instructions in the green section on the right. If you run into trouble, or want to unlock the full power of the LIMS, read through the blue manual section on the right hand side. 

# Table of Contents
1. [Downloading](https://github.com/biocodellc/biocode-lims/wiki#downloading)
1. [Getting Help](https://github.com/biocodellc/biocode-lims/wiki#getting-help)
1. [LIMS](https://github.com/biocodellc/biocode-lims/wiki#lims)
1. [Assembly](https://github.com/biocodellc/biocode-lims/wiki#assembly)
1. [Analysis](https://github.com/biocodellc/biocode-lims/wiki#analysis)
1. [Reporting](https://github.com/biocodellc/biocode-lims/wiki#reporting)
1. [Submission](https://github.com/biocodellc/biocode-lims/wiki#submission)
1. [LIMS Plugin Release Instructions](https://github.com/biocodellc/biocode-lims/wiki#lims-plugin-release-instructions)
1. [LIMS Server](https://github.com/biocodellc/biocode-lims/wiki#lims-server)

# Downloading

By downloading and installing these plugins, you agree to the [terms of use](terms-of-use).  Additional information on downloading and setting up the LIMS plugin can be found [here](download-info).

  * All releases of the LIMS plugin can be downloaded from:  [The Biocode LIMS GitHub]
  * For the Genbank Submission Plugin, please visit [The Geneious Website]

  [The Biocode LIMS GitHub]: https://github.com/biocodellc/biocode-lims/releases
  [The Geneious Website]: http://www.geneious.com/plugins

# Getting Help
The Biocode plugins are complex, and while learning how to use them can seem like a daunting task, help is available. Your first port of call should be the [introduction video], which walks you through the plugins. You can find a more detailed reference in the manual (available on the right of this page), and a list of frequently asked questions below.

A user community, and technical support is available from <http://connect.barcodeoflife.org/group/lims>.  Here, you can engage with the wider community, get help from experienced users, and make suggestions about how to improve the plugins.

If you have and questions or suggestions that you don't want to post to the community, you can email <support@mooreabiocode.org>

  [introduction video]: http://assets.geneious.com/demonstrations/biocode.html

# LIMS
  * [Key Concepts](Key-Concepts) - Key concepts that you need to know before using the biocode plugin.
  * [Workflows](Workflows) - It is important that you understand how workflows work before entering data.
  * [Entering Data](Entering-Data) - How to enter data into the LIMS, from your first plate through to cherry picking failed reactions for a second try.
  * [Searching](Searching)- How to intelligently search your data in the LIMS
  * [Collating Workflows](Collating-Workflows) - Workflows can be combined into summary views for project managers and troubleshooters.
  * [Printing](Printing)- All views of the LIMS data are fully printable. This section explains how to get the most out of printing.
  * [Export](Export) - The biocode plugin supports exporting plates and summary views to excel, as well as a selection of other formats.
  * [Creating-a-Mysql-LIMS-Database](Creating-a-Mysql-LIMS-Database) - Information on creating a shared mysql database to store your LIMS data.

  
# Assembly

  * [Assembly Workflow](Assembly-Workflow) - A flow diagram describing the full assembly workflow.
  * [Importing Trace Data](Importing-Trace-Data) - How to get your trace data into Geneious.
  * [Binning](Binning) - Group your traces/contigs based on overall quality to speed up the assembly workflow, and quickly identify problem sequences.
  * [Trimming](Trimming) - Trim low quality data and primers from the ends of your sequences.
  * [Mark as Pass/Fail](Mark-as-Pass-Fail) - Mark sequences as having passed or failed in the LIMS
  * [Assembly](Assembly) - Assembling the prepared reads into contigs.

# Analysis
  * [Viewing And Editing Contigs](Viewing-And-Editing-Contigs) - How to make base calls, edit gaps etc.
  * [Alignment Of Consensus Sequences](Alignment-Of-Consensus-Sequences) - Directly compare your contigs by aligning their consensus sequences.
  * [Verify Taxonomy And Loci](Verify-Taxonomy-And-Loci) - Use BLAST to check the taxonomy of your sequences.

# Reporting
  * [Collating Workflows](Collating-Workflows) - Workflows can be combined into summary views for project managers and troubleshooters.
  * [Generating Reports Charts](Reporting) - Tabular reports and charts can be generated from field and lab data.

# Submission
  * [Preparing your documents for submission](Preparing-your-documents-for-submission) - Make sure your sequences are correctly annotated.
  * [Genbank submission](Genbank-submission) - Submit your sequences.
  * [Mark as submitted](Mark-as-submitted)  - Mark your sequences as being submitted in the LIMS.

# LIMS Plugin Release Instructions
Instructions for developers working on release targets for the LIMS plugin are contained in a [release checklist](Release-Checklist).

# LIMS Server
This repository contains the code to run the LIMS Server. The LIMS server is a beta product that can ease connections to the LIMS database and act as an interface to a multi-purpose LIMS backend.  Additional information can be found on the [LIMS Server wiki page](LIMS-server)