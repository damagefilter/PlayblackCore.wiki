### To clarify a few things
And now to the question of all questions.
How many witches do I have to burn to make my game saveable?

Truth is: None.

But if you didn't account for the idea of save-games you might have some refactoring ahead of you.
Because not everything that can be saved by Unity can be saved by us, the users. It's weird and the guys and gals at Unity are aware of that weirdness. But apparently there's nothing to be done about it without major breakage of backwards compatibility.
There's also one idea some people might have that goes like this:

I'll take this MonoBehaviour and put it through some kind of serializer and have it all saved magically.
Forget that. That's not going to work, no matter how you look at it. You can't serialize anything Unity like that yourself.
That means you can't even reliably save your own MonoBehaviour instances.

However, that doesn't mean you can't save the contained data. And that is the very idea the whole SGS is based on.
Save the contained data and some rudimentary information about the original structure. Just enough data to re-construct it when loading a save game.

### Preparing your MBs
Now that we have the above out of the way lets see what we need for the SGS to work. First we need to prepare the MonoBehaviours that we want to save somehow. We do that by marking them as "saveable" for the SGS and additionally specify fields that we want to store.
General rule of thumb: You can't, no matter how you look at it, save a reference to a Unity object. There is a work around though but we will get to that later on.

Lets take a stripped down version of a Player as example. Stripped down in that it just is a bunch of data, no methods.

    public class Player : MonoBehaviour {

        // Easy thing, these are primitives they can be serialized anyway
        private float health;
        private float maxHealth;
        private bool isDead;
        // Bit more complicated but we can do it because Inventory is a class made by us, we can make it Serializable for instance.
        private Inventory mainInventory;
        private Inventory hotbar;
        // This is, by default, impossible to serialize but we'll get to it eventually.
        private Animator mainAnimator;
    }

Okay as mentioned in the comments above we have 3 difficulties with serializing here.
I said, and I stand by that, we can't just put Player through a `BinarySerializer`. It wouldn't work.
So instead we will put the data through the `BinarySerializer` (and others).

First we mark the class Player as Saveable. Only then will the SGS consider the class for storing and restoring.
Then we describe each relevant field to the SGS so it may know how to store it and how to restore it.

    [SaveableComponent] // Mark as saveable
    public class Player : MonoBehaviour {

        [SaveableField(SaveField.FIELD_PRIMITIVE)]
        private float health;
        
        [SaveableField(SaveField.FIELD_PRIMITIVE)]
        private float maxHealth;
        
        [SaveableField(SaveField.FIELD_PRIMITIVE)]
        private bool isDead;
        
        [SaveableField(SaveField.FIELD_SIMPLE_OBJECT)]
        private Inventory mainInventory;
        
        [SaveableField(SaveField.FIELD_SIMPLE_OBJECT)]
        private Inventory hotbar;
        
        // And we don't actually save this. Because it's simply not possible or at least not feasible
        private Animator mainAnimator;
    }

Okay now we have decorated the whole thing. The primitives are easy. There's nothing more to do.

However looking at Inventory you might already start seeing problems popping up left and right. This approach here assumes that Inventory is a class that's fully serializable with the `BinarySerializer`. 
It could also be a ProtoContract and you could mark it as FIELD_PROTO_OBJECT.

And here starts your refactoring work if you didn't consider saving before (most probably).
In order to make it possible to save Inventory you must decouple it completely from Unity. It must represent only serializable data. I am afraid there is no feasible way around that. But here's a pro-tip.

Instead of marking Inventory for saving you can use a Property that accesses, for instance, serializable item lists inside the inventory (and to be frank, that's likely the only relevant thing, right?).

    [SaveableComponent] // Mark as saveable
    public class Player : MonoBehaviour {

        [SaveableField(SaveField.FIELD_PRIMITIVE)]
        private float health;
        
        [SaveableField(SaveField.FIELD_PRIMITIVE)]
        private float maxHealth;
        
        [SaveableField(SaveField.FIELD_PRIMITIVE)]
        private bool isDead;
        
        private Inventory mainInventory;
        
        private Inventory hotbar;
        
        [SaveableField(SaveField.FIELD_SIMPLE_OBJECT)] // simple_object can do lists and arrays of simple objects too.
        private List<Item> MainInventoryItems {
            get {
                return mainInventory.Items;
            }
            set {
                mainInventory.Items = value;
            }
        }
        
        [SaveableField(SaveField.FIELD_SIMPLE_OBJECT)]
        private List<Item> HotbarItems {
            get {
                return hotbar.Items;
            }
            set {
                hotbar.Items = value;
            }
        }
        
        // And we don't actually save this. Because it's simply not possible or at least not feasible
        private Animator mainAnimator;
    }

There you go. This works!

Now. About the Animator reference. We can't put that into a save file.
But this reference is assigned from Unity and Unity seems to be perfectly capable of storing this.
For instance in prefabs. And here comes the workaround.

The SGS is actually able to load prefabs and project the stored data on these prefabs.
So if Player was on a prefab, the Animator reference exists on the prefab.
All we need to do is to discard the original Player prefab from the scene when loading and create a new one.
Put the stored data in. Done.

How exactly that works is part of yet another page.

This here concludes how to prepare your MBs for saving.