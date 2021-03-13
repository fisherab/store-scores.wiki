# Setting options
Under "Dashboard/Settings/Store Scores" is an options page which you need admin rights to access. This simply specifies the number of managers and of competitors you can add to a competition before clicking on the update button.

# Adding a competition
Use + New Competition along the top or "DashBoard/Add New"

* Enter the competion type. Each [[competition type is defined by a piece of code|Adding-a-new-Competition-Type]] 

* Then enter how many games are to be played in each match - typically one or best of three.

* Then add the manager or managers. As a manager you need to specify both players when recording a result. You may choose to have no manager but add yourself as a manager when you need to record a result for someone and then remove yourself again. The number of managers to add before using the update button is defined in the settings options.

* Finally choose each competitor from the list of club members registered on the web site. The number of competitors to add before using the update button is defined in the settings options.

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
