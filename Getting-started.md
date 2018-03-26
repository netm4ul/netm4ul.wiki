# Netm4ul

Netm4ul is a distributed recon & pentesting tool.

## Running NetM4ul with Docker (recommanded)

```
git clone https://github.com/netm4ul/netm4ul
vim netm4ul.conf # change credentials (db, api, etc...)
docker-compose up --build # you can add the "-d" option to detach your terminal, but you will need to "docker log" to see dev traces
```

This should download and run :
- 1 master node of NetM4ul (`netmaulserver`)
- 1 client node of NetM4ul (`netmaulclient`)
- 1 mongodb database with data stored in the `./data/db` directory

NOTE : If running with the provided `docker-compose.yml`, the `netm4ul.conf` **must** use the "container_name" of each service for their ip. (eg : set the database ip to "mongodb" in our case)

## Running without Docker

Netm4ul only needs one MongoDB database
- [Mongodb database](https://www.mongodb.com)

If you are building it from source, you will also need 
- [Go](https://golang.org/)
- [Dep](https://github.com/golang/dep)

You can use `make` to build sources.

Some modifications to the config file are required.
```
vim netm4ul.conf # change credentials (db, api, etc...) and ip / ports
```

Then, you will need to run one master and one client (node) instances.
```
./netm4ul -server # in one terminal
./netm4ul -client # in  another terminal
```

## Control your nodes

Netm4ul has a command line interface :
```
./netm4ul -targets <somedomain,ip,ip range(CIDR)>
```

You can enable (temporary) auto-completion with :
```
source<(./netm4ul -completion)
```

There is also the HTTP Rest API, running on port `8080` by default.

2 more UI are WIP : interactive CLI and a web ui
