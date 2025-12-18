The JDN mobile app uses a TCP server to communicate with JDN online services. (On the browser they use a WebSocket but it's not the most interesting client.)

If you want to contribute, I recommend using [mitmproxy](https://www.mitmproxy.org/). Personally I use the WireGuard mode which allows seeing raw TCP traffic.

## Payloads

Payloads are constructed with two parts:

```
001o{"func":"sync","sync":{"o":1765998825056,"r":0,"t":0,"d":0}}
```

- The first 4 bytes are the length of the JSON data
- The rest of the payload is the JSON data

The `func` JSON key will ALWAYS be present - this identifies the "event" type.

## Events types

I made a dump of the game's C# source code metadata (means I only have classes/functions names, not their bodies) with Frida. Here's the list of all the events that the socket can send/receive:
```csharp
enum FuncID
{
    protocolVersion = 0,
    hello = 1,
    func = 2,
    sync = 3,
    ping = 4,
    pong = 5,
    countdownStarted = 6,
    registerForAutoPairing = 7,
    suggestedRoom = 8,
    roomController = 9,
    joinRoom = 10,
    playerJoined = 11,
    controllerChanged = 12,
    otherPlayerJoined = 13,
    roomClosed = 14,
    playerKicked = 15,
    otherPlayerKicked = 16,
    leaveRoom = 17,
    otherPlayerLeft = 18,
    registerDeviceToHouston = 19,
    updatePayedForExpiration = 20,
    navContinue = 21,
    navRest = 22,
    selectCoach = 23,
    coachSelected = 24,
    discardGhosts = 25,
    tabRest = 26,
    playlistSelected = 27,
    racetrackColorUpdated = 28,
    selectSong = 29,
    songSelection = 30,
    songSelected = 31,
    deselectSong = 32,
    songDeselected = 33,
    compensatePlayer = 34,
    playerCompensation = 35,
    songLaunch = 36,
    songStart = 37,
    tutorialStarted = 38,
    stopSong = 39,
    songAborted = 40,
    songEnd = 41,
    getDancerCard = 42,
    virtualPayPerPlayPurchase = 43,
    virtualPurchase = 44,
    appleValidatePurchase = 45,
    googleValidatePurchase = 46,
    purchaseValid = 47,
    purchaseInvalid = 48,
    playerScoredPhone = 49,
    playerEndScore = 50,
    playerFeedBack = 51,
    popupDisplayedOnClient = 52,
    setCountry = 53,
    crashServer = 54,
    videoDelay = 55,
    bufferStart = 56,
    bufferEnd = 57,
    notifyData = 58,
    clientSyncCompleted = 59,
    adStarted = 60,
    tutorialEnded = 61,
    masterInfoUpdated = 62,
    mobileMasterUpdated = 63,
    notifyDOWPopUp = 64,
    webViewLoaded = 65,
}
```