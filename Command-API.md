# `Command` class
### Variables:
* `name`:   The name of the command and by which it will be executed
* `desc`:   The description of the command shown by the `help` command
* `author`: The author of the command shown by the `help` command
* `usage`:  The usage of the command shown by the `usage` command
* `dire`:   The directory where the command is executed
* `usr`:    The user that executed the command
### Methods:
* `call(self, args=None)`: The method you need to override. It is executed when the function is called
* `getUsersInfo(self)`: This method will return a `UsersInfo` object with PercOS information, it needs to be run by an admin user
* `setUsersInfo(self, usersinfo)`: This method will get a [`UsersInfo`](#usersinfo-class) object as an argument and set PercOS data accordingly, it needs to be run by an admin user
# `UsersInfo` class
