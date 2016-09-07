1. public JSONObject getJSONStatisticsOfPlayerById(String id)
Given id of a player method returns his statistics in JSON format.
Example input:
"76561197990828076"
Example return:
{"kills":58642,"wins":1420,"losses":1673}
When player is not found, method writes it in logger and return null.
2. public Player findPlayerById(String playerId)
Given id of a player method returns a player instance.
Check player model for further information.
3. public String getName(String playerId)
## ## ## ## ## Given id of a player methord returns his name.
## ## ## ## ## Example input:
## ## ## ## ## "76561197990828076"
## ## ## ## ## Example return:
## ## ## ## ## "kaimada"