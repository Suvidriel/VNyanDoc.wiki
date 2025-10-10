# Announcing VNyan × Crowd Control! (WIP)

VNyan has proudly partnered with [Crowd Control](https://crowdcontrol.live) to make VTubing even more interactive!  This first-of-it's-kind partnership brings new ways to bridge the divide between the performer, the game, and the audience!

To be direct: VNyan users can now connect their Crowd Control account to allow the Node Graph to react to effects sent to a Crowd Control supported game, or even create your own custom "menu" of effects that allow your viewers to interact directly with your model or your stream!

## Table of Contents

  * [Connecting to Crowd Control](#connecting-to-crowd-control)
  * [Integration with In-Game Effects](#integration-with-in-game-effects)
    + [Copying Nodes from Crowd Control](#copying-nodes-from-crowd-control)
    + [Using Game Effect Nodes in VNyan](#using-game-effect-nodes-in-vnyan)
  * [Custom Crowd Control Effects](#custom-crowd-control-effects)
    + [Effects Menu Panel](#effects-menu-panel)
    + [Effect Editor Form](#effect-editor-form)
    + [Using Custom Effect Nodes](#using-custom-effect-nodes)
    + [Managing Custom Effects in Crowd Control](#managing-custom-effects-in-crowd-control)
  * [Example Content](#example-content)
    + [Game Effect Integration](#game-effect-integration)
    + [Custom Effect Integration](#custom-effect-integration)

## Connecting to Crowd Control

To get started, you'll need to authorize VNyan to access your Crowd Control account.  This allows VNyan to see your current list of Custom Effects as well as listen and respond to incoming effect requests from a Crowd Control session.

This step is accessed through your VNyan settings:
1. Open the VNyan Menu UI
2. Click on the Settings button to open the settings panel
3. Navigate to the Connections section
4. choose the Crowd Control tab. You'll be presented with a small panel that shows your current connection status to Crowd Control.
5. Click on the "Connect" button.  This will open a browser tab to Crowd Control's auth site
6. If prompted, log into Crowd Control by selecting the service associated with your Crowd Control Account
7. You will be presented with a consent screen asking if VNyan should be allowed to access your account, and describes which permissions it requires.  Review these details and click Authorize to proceed
8. The Crowd Control panel in VNyan should now indicate that you're connected to Crowd Control!  VNyan will remember this, so you should need to do this again unless you opt to disconnect the account

![c41f7473e3ebd15e676630ddc59fc74f](https://github.com/user-attachments/assets/fe0f927c-002a-4d0f-a768-3813bbb44ed4)

![7feb1af346bf46eda48311b7fe290436](https://github.com/user-attachments/assets/11f6de67-86cf-41f0-8064-52fbcba3d2d9)

<img width="734" height="389" alt="image" src="https://github.com/user-attachments/assets/c8704753-b96f-4c4a-bae1-14ac353deab2" />


## Integration with In-Game Effects

Integrating VNyan with Crowd Control's in-game effects is very easy!  This is done through special nodes that can be copied right from the Crowd Control app and pasted into your Node graph!  Nodes react to instant effects as well as the starting and stopping of timed effects, giving you the power to create immersive, interactive on-stream experiences that sync with the chaos your viewers are bringing into your game! 

### Copying Nodes from Crowd Control

Crowd Control Game Effect nodes are a special type of node that aren't available in VNyan's node browser UI, as each node is unique to a specific game and effect.  Instead these can be copied from within the Crowd Control desktop app.  Please note that this feature is only visible in Crowd Control while VNyan is running.

Finding and copying a node for a game effect takes just a few clicks:
1. In the Crowd Control desktop app, select your desired game
2. Navigate to the Effect Manager
3. Find the game effect that you'd like to copy a node for
4. Click the VNyan-branded button on the effect entry to copy the node to your clipboard!
5. In VNyan, right-click an open area in one of your Node Graphs, and choose "Import CC Node" to add the node to your graph!

![3df7471bfc29375c26bc4137864e4239](https://github.com/user-attachments/assets/c3987552-b862-4cbb-9c22-2f83f627c0a8)

![a39f7fb954e14d8cf86d994f6a2b8327](https://github.com/user-attachments/assets/a6a8119e-2835-41bf-a547-0aa94fb2e49b)


### Using Game Effect Nodes in VNyan

Crowd Control Game Effect nodes are Callback Nodes that are activated on response to specific effect requests from a Crowd Control session.  These are configured according to the type of effect and specific elements of the effect itself:

Based on the effect type, you'll get some of these Output Sockets that trigger in response to effect requests:

- Effect Activated: Instant effects only. Triggers when the relevant game effect is activated in Crowd Control
- Effect Started: Timed effects only.  Triggers when the relevant game effect starts or resumes in Crowd Control
- Effect Stopped: Timed effects only.  Triggers when the relevant game effect completes or pauses in Crowd Control

Note: It is important that your graph handles both the Effect Started and Effect Stopped sockets for timed effects!  Many games have situations that may pause a timed effect temporarily or cause it to end earlier than the set duration.  Only handling the Effect Started condition will lead to sync issues between your graphs and the actual active Crowd Control effects in-game.

Based on the effect's structure, you'll also get some of these Value Sockets that provide details about the request to use in your graphs:

- RequestID (text): a unique ID for the specific effect request from Crowd Control. This value has very niche use cases and you likely won't need to use it
- Viewer Name (text): the display name of the viewer who requested the effect
- Coin Cost (number): the amount of coins spent by the viewer in order to request the effect
- Duration (number): timed effects only.  The total intended duration of the effect in miliseconds
- Quantity (number): effects that support quantity only.  The quantity chosen by the user when requesting the effect
- List Parameters (text): If the effect has color-selection parameters, there will be a value socket for each one
- Color Parameters (color): If the effect has color-selection parameters, there will be a value socket for each one

<img width="750" height="281" alt="image" src="https://github.com/user-attachments/assets/c153a648-1dd5-46d3-8982-487e3d3622d8" />

## Custom Crowd Control Effects



### Effects Menu Panel

y

### Effect Editor Form

y

### Using Custom Effect Nodes

y

### Managing Custom Effects in Crowd Control

y

## Example Content

(WIP)

### Game Effect Integration

y

### Custom Effect Integration

y