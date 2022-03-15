Dialling a number is simple. Assuming you have 2 devices connected, one device wants to call the other device.
```
await devA.dial(devB.getPhoneNumber())
```

Or simply provide the number to dial yourself.
```
await dev.dial('*86')
```