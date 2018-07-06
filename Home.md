SLH is a client application compatible with Second Life and OpenSim that exposes a remote interface to allow remote avatar scripting capability. A separate process can control SLH in order to make requests to the client and subscribe handlers to events via bidirectional JSON-RPC methods over a WebSocket connection.

When SLH runs with the `StandaloneAddress` argument set (e.g. `localhost:5757`), navigating there will present you with a basic standalone web interface.

## Example programs
You can run these in your browser console and try them out.

### Accept Teleport Lures
from specific avatars
```js
(async() => {
let connection = await OpenWebSocket("wss://localhost:5756", "SLH-Message-Protocol-0001");
let client = new SLHClient(connection);
let accept_teleport_lures_from = ["Philip Linden"]; // Add your avatar name to this list
client.EvalAddEventHandler("Self.IM", (sender, args) => {
    let is_managing_avatar = accept_teleport_lures_from.includes(args.IM.FromAgentName);
    let is_teleport_lure = args.IM.Dialog == 22; // RequestTeleport
    if(is_managing_avatar && is_teleport_lure) 
        client.Eval("Self.TeleportLureRespond", args.IM.FromAgentID, args.IM.IMSessionID, true);
});
})()
```

### Announce Selected Objects
```js
(async() => {
let connection = await OpenWebSocket("wss://localhost:5756", "SLH-Message-Protocol-0001");
let client = new SLHClient(connection);
await client.EvalAddEventHandler('Avatars.ViewerEffectPointAt', async (sender, args) => {
    if(args.TargetID == NULL_KEY)
        return;
    let avatars = await client.Eval('GetAllAvatars');
    let source_avatar = Enumerable.from(avatars).first(a => a.ID == args.SourceID);
    let target_object = await client.Eval('RequestObjectPropertiesFamily', args.TargetID);
    client.Eval('Say', source_avatar.Name + " selected object \"" + target_object.Name + "\"");
});
})()
```