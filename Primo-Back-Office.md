Step 5: Customize the Primo Back Office:

> (a) Create a new file splitter.

> (b) Modify the file splitter parameters.

> (c) Create a new data source.

> (d) Create a copy of your existing Alma normalization rules and customize:

> > a. Disable the control_alma_id normalization rule.

> > b. Customize the display_source normalization rule.

> > c. Customize the local display normalization rule.

> > d. Disable the display persistent link normalization rule.

> > e. Disable the local link normalization rule.

> > f. Customize the local search normalization rule.

> > g. Customize the search_scope normalization rule.

> > h. Customize the local facet normalization rule.

> (e) Create a load pipe.

> (f) Create a delete pipe.

> (g) Schedule the load and delete pipes.

> (h) Create a new scope value.

> (i) Add the scope value to your default and other search scopes.

Notes: 

1. For Step 5.c, when creating your data source, remember that the Source Format should be MARC21 or the same format as the data source for your Alma instance.

2. For Step 5.d.a, since the Alma Get It Template uses the almaid and the incoming Alma records are being merged with their existing Alma records, the Control Alma ID will need to be disabled in the normalization rules in order to get Primo requests to work.

3. For Step 5.d.c, you modify your local display_source normalization rule to differentiate the Alma API source from the Alma Catalog.  Since we’re looking for books or monographs, we search for “am” in the leader of the MARC records.

4. For Steps 5.d.d and 5.d.e, since new book titles will be added and deleted from the New Books list on a daily basis, the custom persistent link fields (in our case lln01 and lds29) will need to be disabled, so the persistent link will default to the permanent existing Alma persistent link.

5. For Steps 5.d.c, 5.d.f, 5.d.h, we you will need to modify your display (lds), search (lsr), and facet (lfc) conditions as to what MARC field you use to receive titles.  We used lds38, lsr38, and lfc38 and use conditions to add our catalogers’ initials to MARC field 936, subfield c.  We also write a transformation constant to the records to add the phrase, “Books Received in the Last 7 Days”

6. For Step 5.d.g, in addition to using a condition to add our catalogers’ initials to MARC field 936, subfield c, we write a transformation constant search_scope to add the phrase, “GETTY_NEWBOOKS”, so we can letter add the search scope value to our view.

7. For Step 5.e, the Source Directory in the load pipe screenshot is a bit truncated and refers to this directory: /exlibris/primo/newTitles/newBooks

8. For Step 5.g, since ExLibris performs Alma system maintenance on most Sundays, the load and delete pipes are scheduled to run every day, except Sundays.
