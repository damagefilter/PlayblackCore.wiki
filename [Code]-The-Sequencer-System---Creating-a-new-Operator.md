First things first: Terminology.

An operator is, in fact, a combination of a ModelTask implementation and an ExecutionTask implementation,
both being part of the underlying BehaviourTree implementation based on the JBT library.

On the BehaviourTree level a ModelTask exists to describe the execution tree while the ExecutionTask
will be used, at runtime, to execute the tree.

Additionally there is another model layer on top of that which exists to make Unity serialize
the whole BT properly and store default context data which is passed down to the ExecutionTask at runtime.

Since this documentation is aimed at the programming folks, I'll assume you know some BehaviourTree terminology
and for brevity will exemplify creating a new Operator on the simplest of things: A "Display Message Operator".

This is a leaf task so it doesn't take any children and therefore has no child structure.
How to describe this is up for another page of documentation.

### The Model
So let's get our hands dirty by creating a ModelTask implementation. Lets call it MessageModel and it can be anywhere in your project. Doesn't matter:

    public class MessageModel : ModelAction {

        public override ExecutionTask CreateExecutor(IBTExecutor btExecutor, ExecutionTask parent) {
            return new MessageExecutor(this, btExecutor, parent);
        }
    }
That's it. As you can see it has a CreateExecutor method that returns the Executor for the model.
We will take care of the MessageExecutor later as it comes with a bunch of things to implement.

Important bits:
* We implement a ModelAction which is a leaf task because we need no children or decorate other tasks
* Should be a public class
* Namespace for the ModelAction is ```Playblack.BehaviourTree.Model.Task.Leaf```

Next thing we need to do is to describe our new Operator to the Sequencer system.
We do that by decorating it with an attribute that can be found in the namespace ```Playblack.BehaviourTree```

    [ModelDataDescriptor("Display Message", DescriptorType.GAMEPLAY, 0, typeof(MessageExecutor))]
    public class MessageModel : ModelAction {
        public override ExecutionTask CreateExecutor(IBTExecutor btExecutor, ExecutionTask parent) {
            return new MessageExecutor(this, btExecutor, parent);
        }
    }
Amazing!

So what are all the parameters in this thing?
* 1 is the display name used when selecting operators and when displaying in the structure view of the sequencer editor
* 2 is the Category to put it in. There are 3 categories AI (for AI Operators), LOGIC (Inverters, Sequences, Conditions etc) and GAMEPLAY (In-Game triggers, messages, weather changes, stuff like that)
* Number of children to accept. -1 means an infinite number anything else limits it
* 4 is the Executor this model produces. It's used to find the fields which can be populated via the editor. You'll see what I mean shortly!

### The Execution
Lets have a look at a simple Execution action that implements "Display a message behaviour".

    public class ChatMessageExecutor : ExecutionAction {
        // FieldDefinition decorated fields are populated by Spawn() method automatically, before InternalSpawn is called
        [FieldDefinition("Message to display", Playblack.BehaviourTree.ValueType.TEXT)]
        private string displayMessage;


        public ChatMessageExecutor(ModelTask modelTask, IBTExecutor executor, ExecutionTask parent) : base(modelTask, executor, parent) {
        }
		
        protected override void RestoreState(DataContext context) {
            // chat message context data doesn't change, nothing to do
            // But usually this can be used to restore a previously saved state
            // when, for instance, this is a part of an AI sequence
            // You can use this , for instance, to store aggression levels accross
            // Behaviour changes.
        }

        protected override DataContext StoreState() {
            // Store a DataContext object for later re-use,
            // when this executor is entered again.
            // Called when this executors Tick() returns anything else than RUNNING
            return null;
        }

        protected override void InternalSpawn() {
            // Here you can get the actor object for the executed behaviour tree.
            // In our case however, we don't need any of this.
            // We shall cover this in-depth in another article.
        }

        protected override void InternalTerminate() {
            // Logic to execute when this executor is explicitly terminated
        }

        protected override TaskStatus InternalTick() {
            new MessageEvent(this.displayMessage).Call();
            return TaskStatus.SUCCESS;
        }
    }

So what do we have here?

This is a simple behaviour doing really nothing but firing a MessageEvent (via the Event API provided in this package) which will, in this example, notify a UI somewhere to display the passed on displayMessage string.
I kept the DataContext handling methods unimplemented for brevity. We will cover these later.

The important bits are the InternalTick() method and the field displayMessage. First, lets have a look at displayMessage. It is decorated with a FieldDefinition attribute. Remember in MessageModel where you passed a typeof MessageExecution to the ModelDataDescriptor attribute?

That's why you do it. The ModelDataDescriptor will read FieldDefinition attributes from the MessageExecution. It does that to properly configure the local data context and also so it knows how and what to display when
editing the data of the model (in this case editing the displayMessage contents).

FieldDefinition takes up to 3 parameters.
* 1. The name to display when editing this field
* 2. The value type of this field (string, int, float or bool). Note: You can put in STRING or TEXT. They only differ in the way their editing field is rendered. TEXT shows a larger input field where String shows inly a one-line input.
* 3. Optional default value to set (as string representation)

The InternalTick method returns a task status. With this you control the flow of the underlying behaviour tree.
There are three relevant states to return.
* RUNNING - Keeps the execution alive to the next tick
* SUCCESS - ends the execution of the task and signifies that it ended with success
* FAILURE - ends the execution of the task and signifies that it ended with failure

As a note:
The execututed behaviour tree in the sequencer is, in fact, a hidden sequence model which executes everything within it
until the last task ended or a failure is received.

And that already concludes how to create a new Operator. That's really it.