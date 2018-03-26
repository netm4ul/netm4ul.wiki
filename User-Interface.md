There is multiple user interfaces available or WIP for netm4ul.

Module provided by the UI are prioritized over the configuration files (if applicable)

## CLI

The command line is the basic user interface.

You can enable the autocompletion with `source <(./netm4ul -completion)` (bash only at the moment)

```
  -client           : Set the node as client
  -completion       : Create bash autocompletion script
  -config <string>  : Custom config file path (default "netm4ul.conf")
  -info             : Prints infos
  -mode <string>    : Mode of execution. Simple alias to list of module. See the config file (default "stealth")
  -modules <string> : List of modules executed
  -no-colors        : Disable color printing
  -server           : Set the node as server
  -targets <string> : List of targets, comma separated
  -verbose          : Enable verbose output
  -version          : Print the version
```

Example :

`./netm4ul -client -config netm4ul.custom.conf -verbose`

`./netm4ul -version`

`./netm4ul -targets 192.168.1.1,192.168.2.0/24,localhost.localdomain -modules traceroute`
