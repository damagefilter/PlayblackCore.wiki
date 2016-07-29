What is it?

It's a system that allows the programmer to define actions and triggers for a MonoBehaviour class.
These actions and triggers can be connected in-editor to create sequences of events.
If you've worked with the IO system of the Source engine before - it's basically that.

Example:
* Player walks through a trigger area.
* Trigger fires a "TriggerEnter" CSP signal
* A "Falling Death Trap" object was wired up to the triggers TriggerEnter signal and on receiving this signal, call the "ActivateTrap" action
* ActivateTrap action is invoked - Player dies because of falling hazard?

This is a very simple example. On the field you can hook up very complex and advanced sequences of signals and actions. Actions can be coded to invoke follow-up signals.
In the example above, the "ActivateTrap" can be written to invoke signals such as "OnActivateTrap". This could then be used to hook up events for what happens when this trap activates.

"Wiring" are shown via red lines in the editor window.

On a gameobject you can have any number of CSP-enabled MonoBehaviours.
When selecting this gameobject as a target, you'll have the option to choose which script you want,
then a list with existing actions is loaded.

More details on how to use this can be found here (TODO add link to usage page ...)