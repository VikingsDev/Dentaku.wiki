## action.py, The `Action` Class
All commands and keywords must inherit `Action`. <br>
Inheriting `Action' you these variables:
### self.author_id <br>
ID of the person who sent this action. <br>
### self.message_object <br>
The action's message object. <br>
<br>Type: [fbchat.Message](https://fbchat.readthedocs.io/en/stable/api.html#fbchat.Message)
### self.thread_id <br>
ID of the chat this action was sent in. <br>
### self.thread_type <br>
Type of the chat this action was sent in. <br>
<br>Type: [fbchat.ThreadType(enum)](https://fbchat.readthedocs.io/en/stable/api.html#fbchat.ThreadType)
### self.client <br>
The Dentaku user account. <br>
<br>Type: [fbchat.Client](https://fbchat.readthedocs.io/en/stable/api.html#client)
### self.author <br>
The object of the person who sent this action. <br>
<br>Type: [fbchat.User](https://fbchat.readthedocs.io/en/stable/api.html#fbchat.User)
### self.database
A dictionary that exists independently of each Action. It is mutable, which means you can change self.database within your Action and that change would be seen in every Action run after that.
<br>Type: [dict](https://docs.python.org/3/tutorial/datastructures.html#dictionaries)
### self.memory
A dictionary that's specific to each user and Action. Allows you to make long term interactions. Example: `rps.py` in the `commands` module.
<br>Type: [dict](https://docs.python.org/3/tutorial/datastructures.html#dictionaries)
### self.gdb
An object representing the VikingsDev Cloud Firestore.
<br>Type: [google.cloud.firestore_v1.client.Client](https://googleapis.dev/python/firestore/latest/client.html)

[Guide on how to use Cloud Firestore](https://firebase.google.com/docs/firestore/quickstart#add_data) <br>
**The equivalent of `db.collection(u'users')` is `self.gdb.collection(u'users')`**


### self.documentation <br>
The documentation object. Contains the properties `"parameters"` and `"function"`. The parameters are to specify what the user should input after calling the action. The function is to describe what the action does.

Example:
```
countdown.py

self.documentation = {

"parameters": "NUMBER",
"function": "To countdown recursively, starting from NUMBER."

}
```

Implement self.documentation in your action by adding the function `define_documentation(self)` within the class of your action.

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