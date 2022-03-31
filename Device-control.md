#### Dialling
Dialling a number is simple. Assuming you have 2 devices connected, one device wants to call the other device.
```
await devA.dial(devB.getPhoneNumber())
```

Or simply provide the number to dial yourself.
```
await dev.dial('*86')
```

#### Writing
You can write text by using this function, when there is a text input field. Supported are all characters, that can be typed via keypad when language is set to english.
```
await devA.write('Free text!')
```

#### Handset
Controling the handset can be done using 2 functions for lifting or hang up
```
await dev.hookOff()
await dev.hookOn()
```

#### Navigation
Handling the navigation can be done with simple calls to the below functions.
```
await dev.up()
await dev.down()
await dev.left()
await dev.right()
await dev.ok()
```

#### Key press
Simulating a key press can be done in a simple way. For a normal or long key press of the corresponding key.
```
await dev.normalKeyPress(KEYS.KEY_LOUDSPEAKER)
await dev.longKeyPress(KEYS.KEY_AST)
```
You can find all keys [here](#supported-keys)

#### Special functions
Some special functions to achieve the following
- restart the device
- factory reset the device
- scroll through a menu until a certain item has been reached
- sleep for some milliseconds
- fake a connected headset
- fake a disconnected headset
- direct login to local admin
- get audio codec negotiated for a call
```
await dev.restart()
await dev.factoryReset()
await dev.scrollUntil('Settings') or await dev.scrollUntil(['End', 'Disconnect'])
await dev.sleep(2000)
await dev.fakeHeadsetConnected()
await dev.fakeHeadsetDisconnected()
await dev.goToAdmin()
await dev.getCodec()
```

#### Supported keys
```
KEY_0
KEY_1
KEY_2
KEY_3
KEY_4
KEY_5
KEY_6
KEY_7
KEY_8
KEY_9
KEY_AST
KEY_HASH
KEY_MESSAGES
KEY_MENU
KEY_PRESENCE
KEY_FORWARD
KEY_FEATURE
KEY_LOUDSPEAKER
KEY_HEADSET
KEY_MUTE
KEY_MINUS
KEY_PLUS
KEY_HOLD
KEY_NAVI_UP
KEY_NAVI_DOWN
KEY_NAVI_LEFT
KEY_NAVI_RIGHT
KEY_NAVI_OK
KEY_SOFT_1
KEY_SOFT_2
KEY_SOFT_3
KEY_SOFT_4
KEY_SOFT_5
KEY_SOFT_6
```