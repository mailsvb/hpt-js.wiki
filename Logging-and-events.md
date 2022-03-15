A device will provide logging and events while being connected.
- log: all messages exchanged between phone and hpt-js
- call: call state changes
- display: the parsed display state object
- led: led state changes
- key: key press and release events
- error: errors occurring during test run or verifications

```
const dev = new Device('1.2.3.4', '123456');
dev.on('log', console.log)
dev.on('call', console.log)
dev.on('display', console.log)
dev.on('led', console.log)
dev.on('key', console.log)
dev.on('error', console.error)
await dev.init(true).then(console.log).catch(console.error)
```