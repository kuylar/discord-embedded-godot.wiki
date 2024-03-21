1. To use this SDK, copy the correct DiscordSDK.gd file to your project.
    - For Godot 3.x: https://github.com/kuylar/discord-embedded-godot/blob/master/plugins/DiscordEmbeddedSDK/DiscordSDK.gd
    - For Godot 4.x: https://github.com/kuylar/discord-embedded-godot/blob/godot-4/plugins/DiscordEmbeddedSDK/DiscordSDK.gd
2. In Project Settings, add the script as an AutoLoad script.
3. In your scripts, call `DiscordSDK.init("YOUR_CLIENT_ID")` in `_ready()`
4. Wait for the `dispatch_ready` event to be fired.
    - If this event isn't firing, then your client ID might be wrong.
5. Call `DiscordSDK.command_authorize("code", ["list", "of", "oauth2", "scopes", "you", "want", "to", "use"], "")`
    - All functions prefixed with `command_` are async functions. Make sure to yield/await them!
6. Do the OAuth flow with the code you received from the function call
7. Call `DiscordSDK.command_authenticate("OAUTH2_ACCESS_TOKEN_YOU_GOT_FROM_YOUR_BACKEND")`
8. Everything should be working now! Except signals. Call `DiscordSDK.subscribe_to_events()` to get all dispatch events in `dispatch_*` signals.
    - You have to call this function after the authentication flow. Otherwise you will get unauthorized errors


> Fun fact: You can load this repository in Godot to load it as a sample project