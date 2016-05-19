Step 5: Customize the Primo Back Office:

> (a) Create a new [file splitter](https://cloud.githubusercontent.com/assets/15346304/10766676/cbb34790-7c95-11e5-826c-92d7b7c5301c.png).

> (b) Modify the [file splitter parameters](https://cloud.githubusercontent.com/assets/15346304/10766690/d787ec4c-7c95-11e5-8346-d2684e56055a.png).

> (c) Create a new [data source](https://cloud.githubusercontent.com/assets/15346304/10924048/1cfc25ba-8239-11e5-8c28-14460392a71f.png).

> (d) Create a [copy](https://cloud.githubusercontent.com/assets/15346304/10766730/119cbbba-7c96-11e5-82a5-f41d7f7b6a51.png) of your existing Alma normalization rules and customize:

> > a. Disable the [control_alma_id](https://cloud.githubusercontent.com/assets/15346304/10766626/988c334a-7c95-11e5-83d9-50dd437136e1.png) normalization rule.

> > b. Customize the [display_source](https://cloud.githubusercontent.com/assets/15346304/10766662/bee6bf38-7c95-11e5-8bef-f0ac42419935.png) normalization rule.

> > c. Customize the [local display](https://cloud.githubusercontent.com/assets/15346304/15405587/5af34c1c-1db7-11e6-8346-583aaf24f304.png) normalization rule.

> > d. Disable the [display persistent link](https://cloud.githubusercontent.com/assets/15346304/10766640/a65f32ce-7c95-11e5-9b08-de10074aca02.png) normalization rule.

> > e. Disable the [local link](https://cloud.githubusercontent.com/assets/15346304/10766652/b3d74f2c-7c95-11e5-8708-97ae18c09ccc.png) normalization rule.

> > f. Customize the [local search](https://cloud.githubusercontent.com/assets/15346304/15405650/9f7537ce-1db7-11e6-9d2a-40c8ddf07d98.png) normalization rule.

> > g. Customize the [search_scope](https://cloud.githubusercontent.com/assets/15346304/15405544/2db86804-1db7-11e6-88dc-33863f936ee3.png) normalization rule.

> > h. Customize the [local facet](https://cloud.githubusercontent.com/assets/15346304/15405686/c53798ee-1db7-11e6-811e-813a3f6af4b8.png) normalization rule.

> > i. Double-check dedup [c1](https://cloud.githubusercontent.com/assets/15346304/15403795/8026f928-1daf-11e6-95e5-b025d00dd3f3.png), [c2](https://cloud.githubusercontent.com/assets/15346304/15403808/8b74687e-1daf-11e6-9b42-8d0a1df28160.png), [c3](https://cloud.githubusercontent.com/assets/15346304/15403820/93d09b5a-1daf-11e6-9bdf-9d359283ba98.png), [c5](https://cloud.githubusercontent.com/assets/15346304/14392100/a8364a46-fd74-11e5-98c1-e86946f9ed28.png) / [f20](https://cloud.githubusercontent.com/assets/15346304/14392126/c608a208-fd74-11e5-9286-cf0494c3aa38.png) normalization rules to make sure that they dedup on the Alma MMS ID in the 001.

> (e) Create a [load pipe](https://cloud.githubusercontent.com/assets/15346304/10766709/f8d076bc-7c95-11e5-9933-6510b9760b28.png).

> (f) Create a [delete pipe](https://cloud.githubusercontent.com/assets/15346304/10766610/8b7df59e-7c95-11e5-8823-ebac1c10a069.png).

> (g) [Schedule](https://cloud.githubusercontent.com/assets/15346304/10766763/34176e9c-7c96-11e5-8b93-6dd3ba8e128d.png) the load and delete pipes.

> (h) Create a new [scope value](https://cloud.githubusercontent.com/assets/15346304/10766743/1f342524-7c96-11e5-9602-f24086d05b47.png).

> (i) Add the scope value to your [default](https://cloud.githubusercontent.com/assets/15346304/10766596/7e0c2b2e-7c95-11e5-9e87-22a18c0e4947.png) and [New Books](https://cloud.githubusercontent.com/assets/15346304/10923644/f9ce10aa-8236-11e5-9a7a-0fe7bdca51f1.png) search scopes.

Notes: 

1. For Step 5.c, when creating your data source, remember that the Source Format should be MARC21 or the same format as the data source for your Alma instance.

2. For Step 5.d.a, since the Alma Get It Template uses the almaid and the incoming Alma records are being merged with their existing Alma records, the Control Alma ID will need to be disabled in the normalization rules in order to get Primo requests to work.

3. For Step 5.d.c, you modify your local display_source normalization rule to differentiate the Alma API source from the Alma Catalog.  Since we’re looking for books or monographs, we search for “am” in the leader of the MARC records.

4. For Steps 5.d.d and 5.d.e, since new book titles will be added and deleted from the New Books list on a daily basis, the custom persistent link fields (in our case lln01 and lds29) will need to be disabled, so the persistent link will default to the permanent existing Alma persistent link.

5. For Steps 5.d.c, 5.d.f, 5.d.h, you will need to modify your display (lds), search (lsr), and facet (lfc) conditions to look for the Record Control Code.  We used lds38, lsr38, and lfc38 and use conditions to look for our record control codes 'c' or 'xrec'.  Code 'c' indicates that the material is fully cataloged.  Code 'xrec' indicates the material is a received order record.  We also write a transformation constant to the records to add the phrase, “All Books Received in the Last 7 Days”

6. For Step 5.d.g, in addition to using a condition to add our catalogers’ initials to MARC field 936, subfield c, we write a transformation constant to the records to add the phrase, “GETTY_NEWBOOKS”, so we can letter add the search scope value to our view.

7. For Step 5.e, the Source Directory in the load pipe screenshot is a bit truncated and refers to this directory: /exlibris/primo/newTitles/newBooks

8. For Step 5.g, since ExLibris performs Alma system maintenance on most Sundays, the load and delete pipes are scheduled to run every day, except Sundays.

9. For Step 5.i, while Primo OTB may already be set up to DEDUP on the Alma MMSID in the 001 in the c1, c2, c3, c5,  and f20 normalization rules, make sure that this is the case; otherwise the new books won’t dedup correctly.

10. Remember to "Deploy All" after you make the changes in the Primo Back Office.