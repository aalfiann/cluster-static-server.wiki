> [Back to Home](https://github.com/aalfiann/cluster-static-server/wiki)
---

## Prerequisites
Assume you have already 3 machine server.
- Master is on 10.0.0.11
- Node 1 is on 10.0.0.12
- Node 2 is on 10.0.0.13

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
$ clone 
```