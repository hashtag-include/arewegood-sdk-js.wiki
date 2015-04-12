# API

This is the arewegood api, exposed as methods off the `require('arewegood')` object.


## [trace]

Given any `JSON.stringify`-able object, logs the data with severity 'trace'.

## [info]

Given any `JSON.stringify`-able object, logs the data with severity 'info'.

## [debug]

Given any `JSON.stringify`-able object, logs the data with severity 'debug'.

## [error]

Given any `JSON.stringify`-able object, logs the data with severity 'error'.

## [uncaughtHandler]

Exposed function designed to be `process.on('uncaughtException', uncaughtHandler)` in order to automagically catch unhandled exceptions

## [on(error)]

Event thrown when something goes wrong internal to arewegood.