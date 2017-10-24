# Northbound API Schema

The northbound API is based on the HTTP server-sent event extension.

## Update Stream API

When every unicorn server starts and finishes its bootstrap, it will send a registration request to the orchestrator. And the orchestrator will know that a new unicorn server is ready. Then the orchestrator can start an update stream connection immediately by using the update stream API.

### Request Example

``` http
HTTP/1.1 200 OK
Connection: keep-alive
Accept: text/event-stream
```

After sending the request, the orchestrator will return a URI for the related control stream API, keep the connection alive and wait for the unicorn server to send the query response from the SSE stream.

### Response Example

``` http
GET /updates/ HTTP/1.1
Host: alto.example.com
Connection: keep-alive
Content-Type: text/event-stream

event: application/updatestreamcontrol
data: {"control-uri": "http://alto.example.com/updates/streams/2718281828459"}

... Waiting for the control operation from the control stream ...

event: application/json
data: {“query-id”: “123456789”, “response”: [ "172.18.0.3", "172.18.0.4" ]}
```

## Control Stream API

The orchestrator can then send some control operations to the `control-uri` which is returned by the initial event of the update stream.

### Request Example

``` http
POST /updates/ HTTP/1.1
Host: alto.example.com
Accept: text/event-stream,application/json
Content-Type: application/json

{
  "action": "add",
  "query-type": "path-query",
  "query-desc": [
        {
          "flow": {
            "dstIP": "192.168.1.100",
            "srcIP": "192.168.2.100",
            "dstPort": 54321,
            "protocol": "tcp"
          },
          "ingress-point": ""
        },
        {
          "flow": {
            "dstIP": "192.168.2.101",
            "srcIP": "192.168.3.101",
            "srcPort": 1234,
            "dstPort": 8080,
            "protocol": "tcp"
          },
          "ingress-point": "172.17.0.2"
        }
    ]
}
```

### Response Example

The unicorn server will return whether the control operation is successful.

Besides the unicorn server will return the query_id if the request ask for adding a query.

``` http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "query-id": "123456789",
    "meta": {
        "code": "success"
    }
}
```