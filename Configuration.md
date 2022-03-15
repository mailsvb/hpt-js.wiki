When the connection has been established, you can read or change the configuration of the device. You need to know the OCMS data item ID.
The setConfig function takes an object of configuration items. All values need to be given as string
```
await dev.setConfig({'clear-conversations': 'true', 'language': 'en', 'e164': '1234567890'})
```

The getConfig function takes an array of items and will return an object of key => value pairs.
```
const config = await dev.getConfig(['language', 'e164'])
```