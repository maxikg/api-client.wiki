If you successfully installed the software you need to configure it. Mainly there are two ways of configuring this software:

 1. Use the default `config.js` and just set some environment variables.
 2. Modify the `config.js` file.

## Using Environment Variables

Currently available variables:

 * `AMQP_URL` - URL to amqp messaging broker
 * `HYPIXEL_KEY` - API key for Hypixel-API (obtained by join via Minecraft on mc.hypixel.net and do `/api`)

Linux and OSX allows you to specify environment variables inline, like: `AMQP_URL=amqp://localhost/vhost HYPIXEL_KEY=your-key node index.js`

In Windows you need to set environment variables by execute the `set` command before executing node:

```
> set AMQP_URL=amqp://localhost/vhost
> set HYPIXEL_KEY=your-key
> node index.js
```

## Modify config.js

The `config.js` file is used by `index.js`.

 * `amqp.url` - The URL to the AMQP messaging broker which should be used.
 * `apis` - An array of functions which register necessary consumer or intervals. See [[Write own API client]]