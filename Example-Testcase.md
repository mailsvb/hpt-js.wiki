An example basic call test case with 2 devices included
```
const { Device, KEYS, DEVICE_TYPE } = require('./hpt.js')

const testName = 'Basic Call 2 devices'

const devA = new Device('1.2.3.4', '123456');
const devB = new Device('1.2.3.5', '123456');
const allDevices = [devA, devB]

async function quitTest(success, errorMsg) {
    quitTest = async function(){};
    console.log(`Exit from ${testName} success[${success}] error[${errorMsg ? errorMsg : ''}]`);
    for (let i=0; i < allDevices.length; i++) {
        await allDevices[i].shutdown();
    }
    process.exit(success === true ? 0 : 1);
}

for (let i=0; i < allDevices.length; i++) {
    allDevices[i].on('error', (msg) => {
        quitTest(false, msg);
    })
}

process.on('SIGINT', quitTest.bind(null, false, 'aborting testcase...'));

async function runTest() {
    console.log(`Initializing ${testName}`);
    for (let i=0; i < allDevices.length; i++) {
        await allDevices[i].init().then(console.log).catch(err => { quitTest(false, (err && err.message) || err); })
    }
    await devA.sleep(500)

    console.log(`Configuring ${testName}`)
    for (let i=0; i < allDevices.length; i++) {
        await allDevices[i].setConfig({'clear-conversations': 'true', 'language': 'en', 'landing-screen': '2'});
    }
    await devA.sleep(5000)

    console.log(`Executing ${testName}`)
    devA.assertIdleState()
    devB.assertIdleState()
    await devA.hookOff()
    await devA.sleep(1000)
    devA.assertDiallingState()

    await devA.dial(devB.getPhoneNumber())
    await devA.ok()
    await devA.sleep(2000)
    devA.assertOutgoingCall({ loudspeaker: false, headset: false })
    devB.assertIncomingCall({ headset: false })

    await devB.hookOff()
    await devB.sleep(2000)
    devA.assertConnectedCall({ loudspeaker: false, headset: false })
    devB.assertConnectedCall({ loudspeaker: false, headset: false })

    await devA.testSpeechPathTo({ otherDevice: devB, length: 5000, minQuality: 3})
    await devB.testSpeechPathTo({ otherDevice: devA, length: 5000, minQuality: 3})

    await devB.sleep(5000)
    await devA.hookOn()
    await devB.hookOn()
    await devA.sleep(3000)
    devA.assertEndedCallIdle({ remotePartyNumber: devB.getPhoneNumber() })
    devB.assertEndedCallIdle({ remotePartyNumber: devA.getPhoneNumber() })

    quitTest(true)
}

runTest();
```