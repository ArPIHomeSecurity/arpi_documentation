The installed `argus-data` command manages the database content. It supports
deleting the current content and creating a predefined data set.

## Clean up database
The `delete` function is used to clean up the database.
It removes all data from the database.

```console
$ argus-data --delete
Clean up database...
 - Clear table disarm
 - Clear table arm_sensor
 - Clear table arm
 - Clear table alert_sensor
 - Clear table sensor
 - Clear table output
 - Clear table keypad
 - Clear table card
 - Clear table zone
 - Clear table user
 - Clear table sensor_type
 - Clear table option
 - Clear table keypad_type
 - Clear table area
 - Clear table alert
Database is empty
```

## Create new environment
The `create` function is used to create a new environment in the database.
```console
$ argus-data --create prod
Creating 'prod' environment...
 - Created admin user
 - Created sensor types
 - Created keypad types
 - Created keypads
Environment created
```

There are different environments prepared:

- `prod` - production environment
- `live_01` - live environment
- `test_with_v3` - V3 board test environment
- `test_with_v2` - V2 board test environment
- `admin_registration` - administrator registration environment

