Biocode searches return four types of documents:

-   Tissue sample documents – Each of these represents a tissue sample
    in the field database. Tissue documents contain collection
    information, and optionally taxonomy and photographs.
-   Plate documents – These represent a plate in the lab database, and
    contain a diagram of the wells, as well as the plate’s thermocycle
    and attached GEL images if available.
-   Workflow documents – These contain a linked set of reactions
    performed on an extraction.
-   Sequence documents - sequences entered into the LIMS when
    traces/assemblies are [marked as pass/fail].

You can perform either a basic search or an advanced search. Basic
searches are performed by entering text into the search box, and return
all documents which have a field with a similar value to the text
entered. You can restrict searches to particular types of documents by
unchecking some of the checkboxes to the right of the search box.

![][1]

Advanced searches explicitly search against particular fields. They are
performed by clicking the “More Options” button. Click the + and –
button to add and remove fields from the search. Choose the fields you
want to search using the leftmost dropdown, and choose the search
condition using the dropdown box to its right.

<table>
<tbody>
<tr class="odd">
<td><p>Here are some useful example searches:</p>
<ul>
<li><strong>Last Modified (LIMS) | Greater Than | 01-May-2010</strong> – All work done after the beginning of May</li>
<li><strong>Plate Name (LIMS) | Contains | “Plate1”</strong> – All plates which have the phrase “Plate1” somewhere in their name</li>
<li><strong>Locus | Contains | “COI”</strong> – All COI workflows and plates</li>
</ul></td>
</tr>
</tbody>
</table>

  [marked as pass/fail]: Mark_as_Pass/Fail "wikilink"
  [1]: Advanced_search.png "Advanced_search.png"