Step 1: Create the [Alma Analysis](https://cloud.githubusercontent.com/assets/15346304/15405282/17f8ff5c-1db6-11e6-8d7e-dd5dbf2b7c95.png):

https://api-na.hosted.exlibrisgroup.com/almaws/v1/analytics/reports?path=/shared/{your_institution}/Reports/booksReceived

Selected Column:
"Bibliographic Details"."MMS Id"

Filters:
> "Physical Item Details"."Receiving  Date" is greater than or equal to timestampadd(sql_tsi_day,-7, current_date)

> "Bibliographic Details"."Suppressed From Discovery" is equal to / is in No

> "Bibliographic Details"."Bibliographic Level" is equal to / is in a; m


Notes: 

1. Our Receiving_Date filter is set to 7 days, but the filter could include any number of X days.

2. You will need to replace {your_institution} with your institution.
