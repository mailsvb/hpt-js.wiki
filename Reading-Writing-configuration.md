When the connection has been established, you can read or write to the configuration of the device. You need to know the OCMS data item ID.
```
await dev.setConfig({'clear-conversations': 'true', 'language': 'en', 'e164': '1234567890'})
const config = await dev.getConfig(['language', 'e164'])
```