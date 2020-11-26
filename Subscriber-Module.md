
This module is used to add, delete and flush subscribers of free5gc database. 

## Requirements

No additional requirements.

## Configuration

It has 2 configuration files. `subscriber.yaml` holds the configuration of the module and `subscriber_ue.yaml` holds the global configuration of the subscribers to add.

You can reload the module configuration files with the command `subscriber# configuration reload`

## Commands

#### Add a fixed number of subscribers

```
subscriber# user random --range <number_to_add> --plmn <plmnid>
```

example
```
subscriber# user random --range 10 --plmn 20893
```

#### Add a subscriber with a specific supi to a plmn

```
subscriber# user register --supi <supi> --plmn <plmnid>
```

example
```
subscriber# user register --supi imsi-2089300000013 --plmn 20893
```

#### List all the subscribers

```
subscriber# user list
```

Note: this will also populate the auto-complete for the delete command

#### Delete a subscriber from a plmn

```
subscriber# user delete <supi>/<plmnId>
```

example
```
subscriber# user delete imsi-2089300000000/20893
```

#### Flush the database from every subscriber

```
subscriber# user flush
```
