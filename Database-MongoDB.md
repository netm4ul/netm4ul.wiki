NetM4ul can store all of it's data into a MongoDB database.

## Security

**Don't expose passwordless MongoBD instance to the internet**

Configure the database user and password combinaison in the `netm4ul.conf` file !

## General structure

Netm4ul uses the collection `projects` from the database named `netm4ul`. The collection `projects` contains a list of Project, each of them are named by the project name defined in the `netm4ul.conf` file.

**Storing data into `results` is mandatory for every modules.** All of other fields are "standard" and should be populated by every modules accordingly.

## Database schema

#### Project : 
```
{
    _id     : ObjectId("1234567890"),
    name    : "TestName",
    updated : new Date(),
    IP      : [
        ObjectID("22222222222222")
    ]
}
```

#### IPs :
```
{
    _id   : ObjectId("2222222222222")
    value : "10.0.0.1",
    port  : [
        ObjectId("33333333333")
    ],
    route : [

    ]
}
```

#### Ports :
```
{
    _id      : ObjectId("3333333333333"),
    number   : 443,
    protocol : "tcp",
    status   : "open",
    banner   : "Nginx 4.3.2.1",
    type     : "http"
    directories : [
        ObjectId("44444444444")
    ]
}
```

#### Directories :

```
{
    _id  : ObjectId("444444444444"),
    name : "index.php",
    code : 200
}
```

#### Route:

```
{
    _id : ObjectId("555555555555")
    source : "10.0.0.123",
    destination : "10.0.0.1"
    hops : [
        {ip : 10.0.0.2, max : 10.123, min : 2.68, avg : 6.92},
        {ip : 192.168.56.1, max : 1.123, min : 0.68, avg : 0.92}
    ]
}
```

#### Final schema (with all "joins") (example)

```
{
    "google":{
        "IP" : [{
            "10.0.0.1": {
                "ports" : {
                    "tcp": {
                        "443": {
                            "status": "open",
                            "banner": "NGINX 4.3.2.1",
                            "type":"http"
                            "directories":{
                                "index.php":{"status":200}
                            }
                        },
                        "53": {
                            "status": "open",
                            "banner": "BIND 9",
                            "type":"dns"
                        }
                    },
                    "udp":{
                        "53": {
                            "status": "open",
                            "banner": "BIND 9",
                            "type" : "dns"
                        }
                    }
                },
                "route" :{
                    {"ip" : 10.0.0.2, "max" : 10.123, "min" : 2.68, "avg" : 6.92},
                    {"ip" : 192.168.56.1, "max" : 1.123, "min" : 0.68, "avg" : 0.92}
                }
            }
        }],
        "results": {
            "nmap":{raw},
            "traceroute":{raw},
            "dirb":{raw}
        }
    }

    "facebook":{
        "IP" : [{
            "10.0.0.1": {
                "ports" : {
                    "tcp": {
                        "443": {
                            "status": "open",
                            "banner": "NGINX 4.3.2.1",
                            "type":"http"
                            "directories":{
                                "index.php":{"status":200}
                            }
                        },
                    }
                }
            }
        }]
        "results": {
            "nmap":{raw},
            "traceroute":{raw},
            "dirb":{raw}
        }
    }
}
```