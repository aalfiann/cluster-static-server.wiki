> [Back to Home](https://github.com/aalfiann/cluster-static-server/wiki)
---

## Prerequisites
Assume you have already 3 machine server.
- Master is on 10.0.0.11:3000
- Node 1 is on 10.0.0.12:3001
- Node 2 is on 10.0.0.13:3002

Because static server is for public use, so you have to set domain name for Master server.
```
10.0.0.11 >> static.yourdomain.com
10.0.0.12 >> no need to have a domain
10.0.0.13 >> no need to have a domain
```

## Setup Master
In this tutorial, I assume that you are already install NodeJS + Git.

1. Login to your SSH
2. Clone or Download cluster-static-server
```bash
$ git clone https://github.com/aalfiann/cluster-static-server.git master-server
```
3. Go inside directory `master-server`.
4. Edit `config-master.js` 
```bash
$ nano config-master.js
``` 
Look at this line.  
```javascript
origin: 'http://localhost:3000',
```
Change it with
```javascript
origin: 'http://static.yourdomain.com',
```
Then add your node server
```javascript
nodeServer: [
  { upstream:'http://10.0.0.12:3001', prefix:'/ns1', http2: false },
  { upstream:'http://10.0.0.13:3002', prefix:'/ns2', http2: false }
],
```
Saved it
