In order to connect to an OpenScape DeskPhone CP device, you need its IP address and admin password.
When running the init method, you can provide 2 parameters.

1. Boolean: (True/False) Initiate the Instrumentation Service to control the device and receive notifications from LED, Display, etc.
2. Integer: (Seconds) Try for the provided timeout in seconds to connect to the device.
```
const dev = new Device('1.2.3.4', '123456');
await dev.init(true, 180).then(console.log).catch(console.error)
```