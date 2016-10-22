### Find locationID from existing data ###
Upload a .csv file with waterbodyIDs (e.g. vatn_lnr, SJOID) and download a file with matching NOFA locationIDs and some addition information. 

NOFA uses unique locationIDs in the form of hexadecimal UUID strings, making them unique both within and outside the database. A locationID is distinctly different from an waterBodyID since a waterbody may contain several sampling stations (each with it's own locationID). For many purposes, however, data are collected only with reference to the waterbodyID. Eigther because this is the real resolution of the data (e.g questionnaires for fish species occurring in a given lake) or because more fine grained resolution is lacking. A water-body may hence contain several sampling locations. This tool is for helping match various waterBodyIDs to NOFA locationIDs

Upload a .csv file, and make sure that file contains one column named after the waterbodyID you want to mach with the NOFA locationID (marked in bold below). This can be either 

 - **no_vatn_lnr** for Norwegian vatn_lnr from NVE, 
 - **se_sjonr** for the Swedish waterbody ID "SJOID" as assigned by SMHI, 
 - **fi_nro** for the Finish waterbody ID "nro" as used in [Järvirajapinta](http://rajapinnat.ymparisto.fi/api/jarvirajapinta/1.0/odata/Jarvi). 

Some internal project lake identifiers also supported (or at least will be when we get them into the NOFA location table) 
 
 - **se_lake_id** referring to the lake_id from the PIKE database
 - **ebint** referring to the cross-national identifier used in the ECCO_BiWA project 

Note that NOFAtools uses the existence of one of these names in the header column of the .csv file to determine which waterbodyID to match against. If the input file contains several of these, then NOFAtools will chose on of them more or less at random or crash with a happy smile. 

This tool is currently set to select only locationIDs referring to a the whole water-body as a sampling site (locationType: waterbody centroid or waterbody outlet). Also, one waterBodyID may reference several locationIDs for above mentioned reasons. Thus, the output file may contain duplicates. The last coloumn of the output file is a logic vector named **is_waterBody_duplicate**. Where one of the duplicates will have a "TRUE" value. This is typically found for "se_sjonr" for which both locationType "waterbody centroid" and "waterbody outlet" are found in the database. 

In addition to the **locationID** and **is_waterbody_duplicate** the tools also returns addition information such as **waterBody** (name of waterbody), **decimalLatitude** and **decimalLongitude** (x and y coordinates in WGS84), **locationType** (can be either waterbody centroid or waterbody outlet), other waterBodyIDs (may not contain information and hence returns NA - No Attribute - data). Note that if any of these columns exist in the original uploaded dataset then they are marked with .x and .y for the original and added columns in the downloaded dataset, respectively (e.g. waterBody.x for the waterBody column in the input data and waterBody.y for the column added by NOFAtools).

Hint: you can save the file as .csv using the save as' function in most spreadsheet editors, like Microsoft-XL or OpenOffice Calc. You can also download a testfile for trying it out [here](https://ntnu.box.com/shared/static/1711m1d3ywpd8wc82m5oq05gg7tvrw5p.csv). 