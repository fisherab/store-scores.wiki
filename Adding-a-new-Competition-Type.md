It is easy to add a new competition type but it requires access to the plugin source code. A file defining a PHP class must be added to the directory includes/competition-types/ which extends the class Store_Scores_Competition_Type. It must implement four functions:

* get_tag() - Returns a short piece of text to uniqely identify the competition type
* get_description() - Returns a pice of html that explains about the competition type and how the winner will be determined
* get_opponents($comp_id, $player_id) - For the competition with an id of $comp_id this returns a list of players id who might play against the player $player_id.
* get_results($comp_id) - Returns a piece of html with the results table. It is expected that the code will react differently for large and small viewports.