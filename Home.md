Welcome to the home of the Biocode LIMS (Laboratory Information Management) Software. The Biocode LIMS software operates as a plugin to the [Geneious software](https://www.geneious.com/) and comprises everything you need to manage your lab and sequence analysis workflows. This wiki serves both as a repository for the plugins themselves (with release notes and links to downloads), and an extensive online manual. You can download the plugin by jumping to the [Downloading section](https://github.com/biocodellc/biocode-lims/wiki#downloading) below.

You can also learn about the Biocode LIMS by reading the [Laboratory Information Management Systems for DNA Barcoding article published in Methods In Molecular Biology](https://www.researchgate.net/publication/225287513_Laboratory_Information_Management_Systems_for_DNA_Barcoding)   

# Table of Contents
1. [Downloading](https://github.com/biocodellc/biocode-lims/wiki#downloading)
1. [Automatic Updates](https://github.com/biocodellc/biocode-lims/wiki#automatic-updates)
1. [Getting Help](https://github.com/biocodellc/biocode-lims/wiki#getting-help)
1. [LIMS](https://github.com/biocodellc/biocode-lims/wiki#lims)
1. [Assembly](https://github.com/biocodellc/biocode-lims/wiki#assembly)
1. [Analysis](https://github.com/biocodellc/biocode-lims/wiki#analysis)
1. [Reporting](https://github.com/biocodellc/biocode-lims/wiki#reporting)
1. [Submission](https://github.com/biocodellc/biocode-lims/wiki#submission)
1. [FIMS Annotation](https://github.com/biocodellc/biocode-lims/wiki#fims-annotation)
1. [LIMS Plugin Release Instructions](https://github.com/biocodellc/biocode-lims/wiki#lims-plugin-release-instructions)
1. [LIMS Server](https://github.com/biocodellc/biocode-lims/wiki#lims-server)

# Downloading

By downloading and installing these plugins, you agree to the [terms of use](terms-of-use).  

  * All releases of the LIMS plugin can be downloaded from our [releases page](https://github.com/biocodellc/biocode-lims/releases)
  * For the Genbank Submission Plugin, please visit the [Geneious Genbank Submission Plugin homepage](https://www.geneious.com/plugins/genbank-submission-plugin/)

# Automatic Updates
You will want to be notified when the Biocode Plugin is updated so you can stay on top of bug and feature improvements to the plugin.
Go to Tools → Preferences → General, and click “Advanced…”. Look for the advanced preference CustomPluginXmlUrl. Select it, click Edit and enter the  following address:

https://raw.githubusercontent.com/biocodellc/biocode-lims/develop/DownloadablePlugins.xml

You will need to restart Geneious for your changes to take affect.  The next time a biocode plugin is released, you will be notified to install it when you start Geneious.

# Getting Help
The Biocode LIMS plugin is complex, and while learning how to use it can seem like a daunting task, help is available. Your first port of call should be the [introduction video](http://assets.geneious.com/demonstrations/biocode.html), which walks you through how to use the Biocode LIMS plugin. 

If you have and questions or suggestions that you don't want to post to the community, you can email <geome.help@gmail.com>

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

# FIMS Annotation
  * [Instructions for Annotating with FIMS Data](FIMS-Annotation) - Annotating with FIMS Data.

# LIMS Plugin Release Instructions
1. Check version number has been incremented in BiocodePlugin.java, release_notes.txt, and build.gradle has been updated
1. Make sure minimum API version is correct
1. Check readme is up to date
1. Build the plugin using ```./gradlew createPlugin``` or ```./gradlew quickCreatePlugin```
1. Create a release on GitHub and upload the gplugin, stored in ```/build/distributions/BiocodePlugin_3_0_15.gplugin``` as an attached asset (GitHub will automatically tag the code)
1. Update PluginVersions.xml and then upload it (location TBD)
1. Merge the release branch into master and develop.  If release notes and version number are overridden in the develop branch by the merge you will have to restore them.
1. Update version number for next release in the release branch.  This should be done only after merging the branch into master.

[Visit Releases](https://github.com/biocodellc/biocode-lims/releases)

# LIMS Server
This repository contains the code to run the LIMS Server. The LIMS server is a beta product that can ease connections to the LIMS database and act as an interface to a multi-purpose LIMS backend.  Additional information can be found on the [LIMS Server wiki page](LIMS-server)