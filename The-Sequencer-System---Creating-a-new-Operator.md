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

TBC