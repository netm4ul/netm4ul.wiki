# API
Netm4ul offers a modular way to access data through a "database API", independent of the underlying database system.

Every data-type safely available are defined in the `core/database/models/*` folder. We use a pre-defined set of data type that we know how to store and load. If a new data-type is required, fill an issue or a PR.
The `Database` interface tells every adapter which method to implement.

There is some general purpose function like : `Name`, `SetupAuth` and `Connect`.


# Add your adapter

see [CONTRIBUTING](https://github.com/netm4ul/netm4ul/blob/master/CONTRIBUTING.md#create-a-new-database-adapter)