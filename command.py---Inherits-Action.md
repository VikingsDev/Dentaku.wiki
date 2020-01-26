## command.py, The `Command` Class
All commands must inherit `command.py`. <br>
Inheriting `command.py` gives you these variables:

### self.user_params <br>
Parameters that the user passed in along with the command. <br>
<br>Example: "!dog p1 p2 p3" <br>
user_params = ["p1", "p2", "p3"] <br>

And all other variables from [action.py](https://github.com/VikingsDev/Dentaku/wiki/action.py)