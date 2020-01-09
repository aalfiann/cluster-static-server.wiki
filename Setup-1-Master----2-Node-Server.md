> [Back to Home](https://github.com/aalfiann/cluster-static-server/wiki)
---

## Prerequisites
Assume you have already 3 machine server.
- Master is on 10.0.0.11:3000
- Node 1 is on 10.0.0.12:3001 >> give it prefix name with `/ns1`
- Node 2 is on 10.0.0.13:3002 >> give it prefix name with `/ns2`

Because static server is for public use, so you have to set domain name for Master server.
```
10.0.0.11 >> static.yourdomain.com
10.0.0.12 >> no need to have a domain
10.0.0.13 >> no need to have a domain
```

## Configuration Master
See example configuration based case above.
```javascript
// all this config is required
const config_master = {

    // x_token header authentication for master API
    x_token: '12345678',

    // x_token header authentication for node API
    node_x_token: '87654321',

    // set origin for master server
    // Origin is the full base url of master server.
    // You can change this origin with domain name like http://yourdomain.com
    origin: 'http://static.yourdomain.com', // without trailing slash

    // set this master server port
    masterPort: 3000,

    // node server list
    nodeServer: [ // you can add more node server
        { upstream:'http://10.0.0.12:3001', prefix:'/ns1', http2: false },
        { upstream:'http://10.0.0.13:3002', prefix:'/ns2', http2: false }
    ],

    // Limit upload size
    limitSize: (50 * 1024 * 1024), // 50Mb

    // Block upload to spesific node destination. 
    blockNode: [], // Ex. ['/ns2','/ns3'] means the file will not upload to /n2 and /ns3.

    // Print the log
    logger: true
    
}

module.exports = config_master;
```
## Configuration Node
Remember that Node 1 prefix name is `/ns1` and Node 2 prefix name is `/ns2`. So you only have to set `nodePrefixName` in `config-node.js`. And check for the `nodePort`.

Example for Node 1:
```javascript
    // set node prefix name for this node server
    nodePrefixName: '/ns1', // without trailing slash but leading slash is required

    // set node port for this node server
    nodePort: 3001,
```

Example for Node 2:
```javascript
    // set node prefix name for this node server
    nodePrefixName: '/ns2', // without trailing slash but leading slash is required

    // set node port for this node server
    nodePort: 3002,
```