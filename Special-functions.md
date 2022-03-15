Some special functions to achieve the following
- restart the device
- factory reset the device
- scroll through a menu until a certain item has been reached
- sleep for some milliseconds
```
await dev.restart()
await dev.factoryReset()
await dev.scrollUntil('Settings')
await dev.sleep(2000)
```