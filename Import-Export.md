# User Import
You could import a table of users, stored in a comma (!) seperated .csv file
### Example:
```csv
firstname,name,password,loginName,groups
test,user,1234,test@test,Admin;lol
```

- The groups are seperated by a semicolon
- Groups that does not exist on the import process are ignored
- Users that exists, are ignored


# User Export
Exports all user data, with censored passwords