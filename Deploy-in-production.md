## Setup

An Apache reverse proxy is defined to forward port 80 to 3000 that is used by the Node server.
[PM2](http://pm2.keymetrics.io/) is used a a process manager.

## Build

cd at the root of this repository then run `yarn build`, that will produce the production environment in the /build directory.

Into /build run `pm2 start server.js`

## Troubleshooting

Make sure that CORS is configured properly in /admin/config/services/cors