If you want to verify the state of an LED, Display or call state, there are some functions that can help you.
Every function will emit an error event on the device when the assertion has failed. This allows you to stop a failing test case at a central point in your test code.

##### Verify LED state
To verify the state of an LED, simply call the below method.
```
dev.assertKeyState(KEYS.KEY_LOUDSPEAKER, 'STEADY', 'GREEN')
```

##### Verify Call state
To verify the call state of the device, simply call the below method. You can provide a string or an array of strings.
```
dev.assertCallState('serviceInitiated')
dev.assertCallState(['established', 'retrieved'])
```
The supported state can be found [here](#call-states)

##### Verify toast/notification
To verify the last text displayed in a toast message (CP400,CP600,CP700) / popup notification (CP100,CP200), call the following method.
```
dev.assertToast('call ended')
dev.assertNotification('call ended')
```

##### Verify selected item
To verify the current selected item by calling the following function.
```
dev.assertSelectedItem('Settings')
```

##### Verify remote party information
To verify the display information of the remote party when connected, incoming or outgoing call. Can show name, number or both.
```
dev.assertRemotePartyInfo('123 Test User')
```

##### Verify idle state
To verify the phone is idle, several checks will be performed specific to the device type.
```
dev.assertIdleState()
```

##### Verify dialling state
To verify the phone is ready to dial a number, several checks will be performed specific to the device type.
This method accepts a json object containing boolean parameters
- loudspeaker (true/false): to be set when call was made via loudspeaker
- headset (true/false): to be set when call was made via headset
```
dev.assertDiallingState({ loudspeaker: true, headset: false })
```

##### Verify incoming call state
To verify the phone is receiving an incoming call, several checks will be performed specific to the device type.
This method accepts a json object containing the following parameters
- headset (true/false): to be set when headset is connected
- remotePartyInfo (string): to be set when remote party information should be verified
```
dev.assertIncomingCall({ headset: true, remotePartyInfo: 'Test User' })
```

##### Verify outgoing call state
To verify the phone is making an outgoing call, several checks will be performed specific to the device type.
This method accepts a json object containing boolean parameters
- loudspeaker (true/false): to be set when call was made via loudspeaker
- headset (true/false): to be set when call was made via headset
- remotePartyInfo (string): to be set when remote party information should be verified
```
dev.assertOutgoingCall({ loudspeaker: true, headset: false, remotePartyInfo: 'Test User' })
```

##### Verify connected call state
To verify the phone is in an active call, several checks will be performed specific to the device type.
This method accepts a json object containing boolean parameters
- loudspeaker (true/false): to be set when call was made via loudspeaker
- headset (true/false): to be set when call was made via headset
- remotePartyInfo (string): to be set when remote party information should be verified
```
dev.assertConnectedCall({ loudspeaker: true, headset: false, remotePartyInfo: 'Test User' })
```

##### Verify hold call state
To verify the phone is holding a call, several checks will be performed specific to the device type.
This method accepts a json object containing boolean parameters
- loudspeaker (true/false): to be set when call was made via loudspeaker
- headset (true/false): to be set when call was made via headset
- remotePartyNumber (string): the remote party ID to be verified in the toast message on CP HI
```
dev.assertHoldState({ loudspeaker: true, headset: false, remotePartyNumber: '1234' })
```

##### Verify held call state
To verify the phone is being held in a call, several checks will be performed specific to the device type.
This method accepts a json object containing boolean parameters
- loudspeaker (true/false): to be set when call was made via loudspeaker
- headset (true/false): to be set when call was made via headset
```
dev.assertHeldState({ loudspeaker: true, headset: false })
```

##### Verify consultation call state
To verify the phone is in consultation callstate , several checks will be performed specific to the device type.
This method accepts a json object containing boolean parameters
- loudspeaker (true/false): to be set when call was made via loudspeaker
- headset (true/false): to be set when call was made via headset
- remotePartyNumber (string): the remote party ID to be verified in the toast message on CP HI
```
dev.assertConsultationCallState({ loudspeaker: true, headset: false, remotePartyNumber: '1234' })
```

##### Verify call ended and phone is idle
To verify the phone has ended a call and is idle, several checks will be performed specific to the device type.
This method accepts a json object containing boolean parameters
- remotePartyNumber (string): the remote party number from the previous call, to verify against toast messages/popup notifications
```
dev.assertEndedCallIdle({ remotePartyNumber: '123' })
```

##### Methods to verify connected device
Some simple methods to identify and verify the connected device
```
dev.getPhoneNumber() returns the configured phone number as string
dev.getDeviceType() returns the device type as number (reference to DEVICE_TYPE)
```

##### Method to verify negotiated audio codec
A simple method to verify the negotiated audio codec of an established call
```
dev.getCodec() returns the negotiated codec of an established call as string
```

##### Method to verify speechpath in a call
Verify the speechpath in an established call between 2 devices. This method accepts a json object containing the following parameters:
- otherDevice (Device): must be set. The remote party device object for the current call.
- length (number in ms): the length of the speech path test run. Defaults to 5000 ms.
- minQuality (number 1-5): the minimum value for VQT (speech quality) for the test result. Defaults to 3.
```
devA.testSpeechPathTo({ otherDevice: devB, length: 5000, minQuality: 3 })
devB.testSpeechPathTo({ otherDevice: devA, length: 5000, minQuality: 3 })
```

##### Method to verify speechpath in one direction
Verify the speechpath in an established call between the connected device and a random remote device capable of handling the proprietary speechpath test commands.
```
devA.startSpeechTestTransmit();
devA.stopSpeechTestTransmit();
devA.startSpeechTestReceive();
devA.stopSpeechTestReceive();
devA.getSpeechTestResults();
```

##### Call states
```
acceptCall
alternateCall
answerCall
callBackCallRelated
callBackMessageCallRelated
campOnCall
clearCall
clearConnection
conferenceCall
consultationCall
deflectCall
dialDigits
directedPickupCall
groupPickupCall
holdCall
intrudeCall
joinCall
makeCall
makePredictiveCall
parkCall
reconnectCall
retrieveCall
sendMessage
singleStepConferenceCall
singleStepTransferCall
transferCall
bridged
callCleared
conferenced
connectionCleared
delivered
digitsDialled
diverted
established
failed
held
networkCapabilitiesChanged
networkReached
offered
originated
queued
retrieved
serviceInitiated
transferred'
```

##### DEVICE_TYPE
```
NONE=0
CP100=10
CP110=11
CP200=20
CP205=21
CP210=22
CP400=30
CP410=31
CP600=40
CP700=50
CP710=51
```