The runtime uses the app config file to determine some values, allowing easy customization of these values.
These include
* The user object location
* The sound to play when the player attacks
* The location to write test results too
* The users max HP and attack power

Each key should be written as follows
* `<add key="UserObjectLocation" value=""/>` file path
* `<add key="UserAttackPower" value=""/>`numerical value
* `<add key="UserHealth" value=""/>` numerical value
* `<add key="HurtSound" value=""/>` file path
* `<add key="DataWrite" value=""/>` file path

Make sure to fill each value!