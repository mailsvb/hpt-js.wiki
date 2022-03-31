#### Connect
In order to connect to an OpenScape DeskPhone CP device, you need its IP address and admin password.
When running the init method, you can provide an object with the following parameters.

1. initTestMode: Boolean(True/False) Initiate the Instrumentation Service to control the device and receive notifications from LED, Display, etc.
2. timeout: int(seconds) Try for the provided timeout in seconds to connect to the device.
```
const dev = new Device('1.2.3.4', '123456');
await dev.init({initTestMode: true, timeout: 180}).then(console.log).catch(console.error)
```

When done running the test case, you should run the shutdown method to disconnect from the phone.
```
await dev.shutdown()
```

#### Logging
Logging is provided via events.
- log: provides details on calling exposed functions
- messages: contains the raw content of data exchanged between hpt-js and device.
```
dev.on('log', console.log)
dev.on('messages', console.log)
```

#### Events
Events will be provided on changes to the current state.
- call: call state changes
- display: the parsed display state object
- led: led state changes
- key: key press and release events
- tone: tones being started or stopped
- km: key module displey updates
```
dev.on('call', console.log)
dev.on('display', console.log)
dev.on('led', console.log)
dev.on('key', console.log)
dev.on('tone', console.log)
dev.on('km', console.log)
```

#### Errors
Error events allow to get notified on failures during the test.
```
dev.on('error', console.error)
```