# Setting options
Under "Dashboard/Settings/Store Scores" is an options page. This simply specifies the mimimum and maximum number of competitors in a competition.

# Adding a competition
Use + New Competition along the top or "DashBoard/Add New"

* Enter the competion type. Each [[competition type is defined by a piece of code|Adding-a-new-Competition-Type]] 

* Then enter how many games are to be played in each match - typically one or best of three.

* Finally choose each competitor from the list of club members registered on the web site. The number of possible competitors is defined in the settings options.

It should be noted that if there are two blocks and a final then this is regarded as three distinct competitions with the two blocks having perhaps six or seven competitors and the final having four. The organiser must assign people to the correct competitions.

# Creating a user facing page.

This probably only contains a series of short codes. For example the shortcodes might be:

    [ss-get-description competition="2021-Prebendal-B1"]  
    [ss-enter-score competition="2021-Prebendal-B1"]
    [ss-show-results competition="2021-Prebendal-B1"]
    [ss-enter-score competition="2021-Prebendal-B2"]
    [ss-show-results competition="2021-Prebendal-B2"]

Where the two blocks will be of the smae type so only need one description.

When the finals are to be played then one might remove the ss-enter-score lines and add the information for the finals to give:
  
    [ss-get-description competition="2021-Prebendal-B1"]  
    [ss-show-results competition="2021-Prebendal-B1"]
    [ss-show-results competition="2021-Prebendal-B2"]
    [ss-get-description competition="2021-Prebendal-Finals"]  
    [ss-enter-score competition="2021-Prebendal-Finals"]
    [ss-show-results competition="2021-Prebendal-Finals"]

At the end of the year one could just have:

    [ss-show-results competition="2021-Prebendal-Finals"]
