Of course you can expand the software for all APIs you would like to use. See [Configuration](Configuration#modify-configjs) for how to let the default standalone version use them.

A client is nothing more than an function which is called on startup. It is called once to register consumers or start intervals. The function takes a [amqplib connection](http://www.squaremobius.net/amqp.node/channel_api.html#connect) as the first argument and a callback function as the second one.

Example implementation: [/lib/api/hypixel.js](https://github.com/maxikg/api-client/blob/master/lib/api/hypixel.js).