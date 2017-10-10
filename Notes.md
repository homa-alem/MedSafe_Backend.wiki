Issues to address:
* Fields in the FDA recall records may change from time to time: the scripts (particularly 1_retrieveMerge.py) may need adjustments in order to adapt to these changes.
* Script 5 should be modified to check for present files rather than using hard-coded names.

* The "3_removeUnits.py" script has some bugs, e.g., it might add or multiply? the total number of units with the items inside parentheses (watch out for really big numbers in the "Clean Quantity"). We are working on improving the rules and perhaps using machine learning to do cleaning.

* When we search for recalls for specific dates on the online database, we download them into separate files based on the "Create Date", while the column "Post Date" refers to the "Date Initiated by Firm". So you might see recalls in a specific file that are related to a recall initiated in another year. We need to have a script to copy records to correct files or just merge all the recalls into one file at the end.