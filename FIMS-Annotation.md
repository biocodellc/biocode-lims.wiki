First:
I was not able to annotate “B08_Lingulidae_1448016_StreamCode_P05_B8_18S” but I figured out the issue.  If you look at the lineage you will see that under “De Novo” in the lineage tab, you will see a child called “Unused Reads” and then under “Unused Reads” another document called De Novo which if you click on you will see the documents we want.  To fix this, you will need to change lineage structure to remove the “Unused Reads”.  

Second:
How to annotate using FIMS data.

There are multiple options for annotating the LIMS with FIMS data.

In the Biocode drop-down, there is both “Annotate with FIMS/LIMS Data” and “Annotate with FIMS Data Only”.   Since the FIMS contains the most current metadata, we want to choose “Annotate with FIMS Data Only”.   

After selecting “Annotate with FIMS Data Only”, there are three options for annotating.  The 2nd and 3rd options I was not able to test since these features require a Geneious license to access annotation data directly.  Also, I don’t think these options are super helpful.  Hence, we’re left with annotating using the first option, which states “You should use a field which is unique for each tissue, or Geneious will choose the first tissue that matches”.

It is vital that we get the name as it appears in the table to match the names of the FWD and REV sequences.

For example: 
I would recommend using the name of the tissueID itself to match, put it in the first position, and separate using a hyphen (“-“).  tissueIDs in the FIMS cannot contain hyphens and thus this is a safe choice to use as a separator.  Thus your names would be:

Name column in Table: “P12_E01_1450563-StreamCode_P05_B6_18s” 
REV = “P12_E01_1450563-StreamCode_P05_B6_18s_SSU_R22.ab1”
FWD = “P12_E01_1450563-StreamCode_P05_B6_18s_SSU_F04.ab1”

In the above case, the tissueID is “P12_E01_1450563”.
If you name your data properly, and use the annotation function as described above, it will work.

