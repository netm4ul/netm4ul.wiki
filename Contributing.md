To contribute to Netm4ul, please read [CONTRIBUTING](https://github.com/netm4ul/netm4ul/blob/master/CONTRIBUTING.md) and the [code-of-conduct](https://github.com/netm4ul/netm4ul/blob/master/code-of-conduct.md) first.

All feature requests, PRs, issues are welcome !

## Structure

The project is written in Golang, and uses the following folders structures.

```
.
├── cmd                         # Source folder
│   ├── api                     # HTTP Api
│   │   └── api.go
│   ├── cli                     # Command line code (args parsing and cli interface)
│   │   ├── args.go
│   │   ├── cli.go
│   │   ├── completion.go
│   │   └── requests.go
│   ├── client                  # Client (node) code
│   │   └── client.go
│   ├── colors                  # Colors package (TODO : change it to log.)
│   │   └── colors.go
│   ├── config                  # Configuration parsing
│   │   ├── config.go
│   │   └── config_test.go
│   ├── handler.go              # Router for master, client or CLI
│   ├── server                  # Server (master node) code
│   │   ├── database            # Database connection
│   │   │   ├── database.go
│   │   │   └── helpers.go
│   │   └── server.go
│   └── session                 # Projects sessions : current projects settings (modules, name...)
│       └── session.go
├── config                      # Module config files.
│   ├── dorks.conf
│   ├── sqlmap.conf
│   └── traceroute.conf
├── docker-compose.yml
├── Dockerfile
├── Gopkg.lock
├── Gopkg.toml
├── LICENSE
├── main.go
├── Makefile
├── modules                     # Modules folders.
│   ├── exploit
│   ├── modules.go
│   ├── recon
│   │   └── ...
│   │   └── ...
│   └── report
├── netm4ul.conf
├── netm4ul.conf.docker
├── README.md
```

### Core

All the core components are located in the `cmd` folder.
The `api` folder contains all the code for the REST api on the Master node.
The `server` folder contains all the code for recieving and storing data in the DB. It's in charge of balancing all the modules on each client node.
The `client` folder contains all the code for client connection to the master node.

### Writing a module

To write your module you will need to implement the Module interface (`modules/modules.go`) and put it into the `modules/<folder>` folders corresponding to your module.

All data produced by your module should write into the MongoDB database using the `WriteDB()` method.
`WriteDB()` **must** write data (at least) in `results` for each project and optionally update the global structure.

To test your module, you will need to Register your module in the `loadModule()` function, available in `cmd/session/session.go`. Then, must enable it in the root config file : `netm4ul.conf`

