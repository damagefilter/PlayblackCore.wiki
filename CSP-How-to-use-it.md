So, by now we've seen what CSP can do and how we implement MonoBehaviours that can utilise it.
However there's still the question of how do we actually rig that all up in-editor?

As mentioned earlier, this whole system is sitting on a GameObject level. That means you're interacting with the outputs and inputs of a single GameObject. That, in turn, means each GameObject that has CSP components on it and you wish to use them with the CSP system must have one `SignalProcessor` component attached.

This `SignalProcessor` does all the plumbing and signal routing behind the scenes. It's the thing that actually does something of your Outputs and invokes (in a very speedy fashion) your configured inputs.
Each CSP GameObject needs to have exactly one of them. It's also the thing that provides the IO Editor.

Lets have an example. I made a `TriggerTeleport` which does teleportation of the GameObject that goes into its trigger volume to a specified target position. Also it inherits from a `FuncTrigger` because it should happen when things enter the trigger volume and I already had a very sophisticated trigger CSP.
Here's its inspector:

![](http://i.imgur.com/kJmmt1Q.png)

You see, it has all the things required. A trigger volume (`BoxCollider2D`), the `TriggerTeleport` and a `SignalProcessor`.
When clicking on the "Open Outputs" button the window appears in which we can edit and rig up outputs for this GameObject.
As I have mentioned earlier, this is a Teleport that inherits from a Trigger CSP. Thus we have Outputs for the whole inheritance at our disposal. Looks like this:

![](http://i.imgur.com/CavRO0S.png)

Lets just assume we want to wire up the OnTeleport output. For example purposes I made another GameObject that we assume will display text in a textbox when triggered to.

![](http://i.imgur.com/3KnLj0L.png)

It's Jimmeh!
Again, there's a CSP component (`EnvMessage`) and a SignalProcessor to communicate. The `EnvMessage` also has some outputs but lets just ignore them for brevity. But we could cause chain reactions here. If we wanted to.

Back on our Teleporter GameObject we now define a target GameObject (JimmehMessageTest) and which output we're interested in. The editor will show in the Inputs section a list of available CSP components (only the EnvMessage in this case) and after selecting it, the list of inputs available on that CSP component. Like this:

![](http://i.imgur.com/8NspBjD.png)

We select SendMessage and voila.

The line in the editor can now be read like this:

 On Teleport, instruct the target JimmehMessageTest to invoke the SendMessage method.

And what this all does:
It teleports the player to a target location and makes Jimmeh say his text in the message box.

#### Side Note:
You might be wondering why you need to address GameObject with names instead of putting in references to scene objects.
This is due to multiple factors.
One being that GameObject references are not saveable in a "Save game" sense. Unity can serialize them but we can't.

Additionally it's because you can address multiple GameObjects with the same name.
For instance if you had multiple GameObjects all starting with the word "Jimmeh" and you types only "Jimmeh" as target,
it will target ALL GameObjects that match the name.

And that already concludes the CSP usage.
