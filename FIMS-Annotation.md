This page offers general guidance on annotating with FIMS data.  

## How to annotate using FIMS / GEOME

![](https://raw.githubusercontent.com/biocodellc/biocode-lims/develop/wiki_images/Field_Login.png)

*fig: The Biocode FIMS Login*

Before you can annotate with FIMS data you will need to LOGIN to the Biocode plugin.  Right click or Control Click (Mac) on the Biocode Plugin option on the menu to login.  **Note that you MUST select "Include Public Projects" when selecting the GEOME option if you want to query on projects that are public (and that are not a member of). **  You have the option of annotating with an Excel Spreadsheet of LIMS data, a custom Mysql database, or GEOME.

Once you are logged in you can begin to annotate.  

Click the Biocode Logo on the top menu and select “Annotate with FIMS/LIMS Data” and “Annotate with FIMS Data Only”.   Since the FIMS usually contains the most current metadata, we want to choose “Annotate with FIMS Data Only”.   

After selecting “Annotate with FIMS Data Only”, there are three options for annotating (and which may change to just a single option later).  Choose the option at the top, which states “You should use a field which is unique for each tissue, or Geneious will choose the first tissue that matches”.

It is vital that we get the name as it appears in the table to match the names of the FWD and REV sequences.

For example: 
I would recommend using the name of the tissueID itself to match, put it in the first position, and separate using a hyphen (“-“).  tissueIDs in the FIMS cannot contain hyphens and thus this is a safe choice to use as a separator.  Thus your names would be:

  * Name column in Table: “P12_E01_1450563-StreamCode_P05_B6_18s” 
  * REV = “P12_E01_1450563-StreamCode_P05_B6_18s_SSU_R22.ab1”
  * FWD = “P12_E01_1450563-StreamCode_P05_B6_18s_SSU_F04.ab1”

In the above case, the tissueID is “P12_E01_1450563”.
If you name your data properly, and use the annotation function as described above, it will work.

Use the "batch rename" function to easily name your files and update your name annotation to a set standard that works for you.

## Troubleshooting tip:
If a sequence fails to annotate, you may see an incorrect lineage.  For example, if you look at the lineage you will see that under “De Novo” in the lineage tab, you may see a child called “Unused Reads” and then under “Unused Reads” another document called De Novo which if you click on you will see the documents we want.  To fix this, you will need to change lineage structure to remove the “Unused Reads”.  
