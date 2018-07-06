SLH is a client application compatible with Second Life and OpenSim that exposes a remote interface to allow remote execution of program instructions. A separate process can connect to SLH to make requests and subscribe event handlers via bidirectional JSON-RPC methods over a WebSocket connection.

When SLH runs with the `StandaloneAddress` argument set (e.g. `localhost:5757`), navigating there will present you with a basic standalone web interface.

## Example programs
You can run these in your browser console and try them out.

### Announce Selected Objects
```js
(async() => {
let connection = WebSocket("wss://localhost:5756");
let client = new SLHClient(connection);
client.EvalAddEventHandler('Avatars.ViewerEffectPointAt', async (sender, args) => {
    if(args.TargetID == NULL_KEY)
        return;
    var avatars = await client.Eval('GetAllAvatars');
    var source_avatar = Enumerable.from(avatars).first(a => a.ID == args.SourceID);
    var target_object = await client.Eval('RequestObjectPropertiesFamily', args.TargetID);
    client.Eval('Say', source_avatar.Name + " selected object \"" + target_object.Name + "\"");
});
})()
```

### Accept Teleport Lures
(from managing avatars)

```js
(async() => {
let connection = WebSocket("wss://localhost:5756");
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