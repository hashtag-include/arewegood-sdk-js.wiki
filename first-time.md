Hey there, using arewegood in js to augment your app's logging functionality is really easy. Here's how:  

__Installation:__  
To get the arewegood sdk, simply: `npm install arewegood`. Even though we're using npm, if you really want arewegood for non-node applications, you can use [browserify](http://browserify.org/) to generate a compatible bundle.

__Configuration:__  
Once you've got the sdk, to configure it, and use it in your app, you can just: `var awg = require('arewegood')('api_key')`, where `api_key` comes from the [arewegood web ui](https://arewegood.io) for a specific project you wish to log data for.

__Usage:__  
This part's even easier. Once you've configured the sdk, you've got your `awg` variable set. This supports the full [awg api](./api), as methods. We also provide a function property, `uncaughtHandler` which will automagically log any uncaught exceptions, if you mount it as such: `process.on('uncaughtException', awg.uncaughtHandler)`. Bam, making lives easier.

__Basic examples:__  
See https://github.com/hashtag-include/arewegood-sdk-js/blob/master/mocks