# Scan API

An API to interact with the scan project.  Please refer to the [API: Documentation](call_api-Documentation) pages for testing details and examples. 

Each of the methods in this API require special authorization.


## Methods

* [network](#scannetwork) - Returns a list of CIDR blocks Shadowserver uses for network scans.
* [target-update](#scantarget-update) - Update the domain target list for an organization.
* [cve-list](#scancve-list) - Returns the list of CVEs identified during network scans.

# scan/network

Returns a list of CIDR blocks Shadowserver uses for network scans.

Fields:
```
apikey : string : your api key
```

Example:

```
$ ./call-api.py scan/network '{}' pretty
[
    "2001:470:1:c84::/64",
    "64.62.197.0/24",
    "184.105.237.192/26"
]
```



## scan/target-update

Update the domain target list for an organization.

Required Fields:

```
apikey : string : Your API key
data   : string : target contents
```

Response:

```
JSON object containing result details
```

The data must contain one or more fully qualified domain names separated by any combination of commas, spaces, or newlines.


Successful Example:

```
$ ./call-api.py scan/target-update '{"data":"www.example.com mail.example.com"}' pretty

{
  "accepted":
        { "count": 2 }
}
```

Error Example:

```
$ ./call-api.py scan/target-update {} pretty
{
  "error": "Access denied"
}
```

A call-api-json.py script is available to send large updates as a JSON file:

```
$ python3 call-api-json.py scan/target-update update.json 
```

Sample update.json:
```
{
    "data": "www.example.com
    mail.example.com"
}
```

## scan/cve-list

Returns the list of CVEs identified during network scans.

Example request:

`python3 call-api.py scan/cve-list '{}' pretty`

Example response:

```
[
  "cve-2017-6736",
  "cve-2018-19410",
  "cve-2019-0708",
  "cve-2019-19006",
...
  "cve-2026-27944",
  "cve-2026-33660",
  "cve-2026-33696"
]

```
