Step 4: Copy the code to /exlibris/primo/newTitles:

> [analysis.sh](https://github.com/reedwards/automated-new-books-list/blob/master/analysis.sh)

> [analysis2bibs.sh](https://github.com/reedwards/automated-new-books-list/blob/master/analysis2bibs.sh)

> [record_split.xsl](https://github.com/reedwards/automated-new-books-list/blob/master/record_split.xsl)

> [removeBibs.sh](https://github.com/reedwards/automated-new-books-list/blob/master/removeBibs.sh)

> [report_js.xsl](https://github.com/reedwards/automated-new-books-list/blob/master/report_js.xsl)

> [saxon9he.jar](https://github.com/reedwards/automated-new-books-list/releases/download/v1.0/saxon9he.jar)

> [split.sh](https://github.com/reedwards/automated-new-books-list/blob/master/split.sh)

Add removeBibs.sh, analysis.sh, analysis2bibs.sh, and split.sh to your Primo crontab (We run Primo in a Linux environment and choose to run the scripts every day except Thursdays and Sundays, as our Getty ITS Department performs system maintenance on Wednesday nights and on most Sundays, ExLibris performs Alma system maintenance. We run the 4 scripts in the early morning.  Of the 4 scripts, removeBibs.sh should run first, followed by the scheduled delete pipe and scheduled Indexing_and_Hotswapping process.  Then, analysis.sh, analysis2bibs.sh, and split.sh should be run.  Then, finally, we run our scheduled load pipe and our Indexing_and_Hotswapping process again.):
###################################

> run the scripts for New Books pipes in Primo

> 00 00 * * 1,2,3,5,6 /exlibris/primo/newTitles/removeBibs.sh

> 15 00 * * 1,2,3,5,6 /exlibris/primo/newTitles/analysis.sh

> 20 00 * * 1,2,3,5,6 /exlibris/primo/newTitles/analysis2bibs.sh

> 30 00 * * 1,2,3,5,6 /exlibris/primo/newTitles/split.sh

Notes:

1. You will need to create 3 new directories on your Primo Linux server- /exlibris/primo/newTitles,  /exlibris/primo/newTitles/records, and /exlibris/primo/newTitles/newBooks

2. When you copy the 4 shell scripts over to /exlibris/primo/newTitles, you will need to make them executable by issuing the chmod command, for example: chmod 755 analysis.sh

3. In analysis.sh, you will need to enter your Box.com username and password and replace {your_institution} with your institution.

4. Your IT Department will have to open your Primo firewall to ftp.box.com or 74.112.184.103 on port 21 and api-na.hosted.exlibrisgroup.com port 443 or 64.74.237.221

5. In analysis2bibs.sh, you will need to replace {your_api_key} with your Alma API key.

6. Initially, when we created analysis.sh, we encountered a bug in the Alma Analytics API/Oracle BI which prevented us from retrieving the list of Alma MMSIDs when using the Alma Analytics API (reference case #00103091). So, we decided to retrieve the Alma MMSIDs from Box.com instead. However, we added commented out code in analysis.sh and analysis2bibs.sh, thinking that ExLibris might fix this bug in the future.  ExLibris did indeed fix the bug in the Alma February 2016 Release, but we decided to keep using Box.com because the maximum number of MMSIDs which can be retrieved per the Alma Analytics API call is 1000 and we didn't want to be involved with complicated multiple API calls, resumption tokens, loops, python scripts, etc...

7. Your file pathing may be different than ours, but make sure that you have absolute, full paths in your scripts if you’re adding your scripts to the Primo crontab.
