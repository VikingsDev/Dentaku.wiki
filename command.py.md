## command.py, The `Command` Class
All commands must inherit `command.py`. <br>
Inheriting `command.py` gives you these variables:
### self.user_params <br>
Parameters that the user passed in along with the command. <br>
<br>Example: "!dog p1 p2 p3" <br>
user_params = ["p1", "p2", "p3"] <br>
### self.author_id <br>
ID of the person who sent this command. <br>
### self.message_object <br>
The command's message object. <br>
<br>Type: [fbchat.Message](https://fbchat.readthedocs.io/en/stable/api.html#fbchat.Message)
### self.thread_id <br>
ID of the chat this command was sent in. <br>
### self.thread_type <br>
Type of the chat this command was sent in. <br>
<br>Type: [fbchat.ThreadType(enum)](https://fbchat.readthedocs.io/en/stable/api.html#fbchat.ThreadType)
### self.client <br>
The Dentaku user account. <br>
<br>Type: [fbchat.Client](https://fbchat.readthedocs.io/en/stable/api.html#client)
### self.author <br>
The object of the person who sent this message. <br>
<br>Type: [fbchat.User](https://fbchat.readthedocs.io/en/stable/api.html#fbchat.User)

### self.documentation <br>
The documentation object. Contains the properties `"parameters"` and `"function"`. The parameters are to specify what the user should input after calling the command. The function is to describe what the command does.

Example:
```
countdown.py

self.documentation = {

"parameters": "NUMBER",
"function": "To countdown recursively, starting from NUMBER."

}
```

Implement self.documentation in your command by adding the function `define_documentation(self)` within the class of your command.

```
def define_documentation(self):
    self.documentation = {
        "parameters": "NUMBER",
        "function": "Counts down recursively from NUMBER."
    }
```

You must run the function define_documentation before retrieving the documentation object or else it will be empty.

> Important: When you define the parameters of your command, please make them capitalized. If you have no parameters, simply use "None" as your parameter. When defining "function", be as concise as possible and reference all possible parameters. 

> (If you are confused, take a peek at the other commands to see self.documentation conventions!)