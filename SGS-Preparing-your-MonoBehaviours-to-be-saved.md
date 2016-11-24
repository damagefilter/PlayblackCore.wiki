### To clarify a few things

If you didn't account for the idea of save-games you might have refactoring ahead of you.
Because not everything that can be saved by Unity can be saved by us, the users. It's weird and the guys and gals at Unity are aware of that weirdness. But apparently there's nothing to be done about it without major breakage of backwards compatibility.
There are also some ideas floating around this topic. Here's one:

#### Serializing objects
If you have hoped you can write whole objects or object trees to disk - I'm bringer of bad news.
You can't. There is nothing stopping you from serializing your own custom objects but you can't save GameObjects and their components just like that. There is work involved to get this going. No matter how you look at it.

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
Now for another example. I think this is an important hint. Lets say we wish to store Position and Rotation of a GameObject. That's very very important information in all sorts of cases. But we can't put an `SaveableField` attribute
to the position and rotation fields of `Transform`. So what do we do?

    [SaveableComponent]
    public class BaseSaveable : MonoBehaviour {
        [SaveableField(SaveField.FIELD_QUATERNION)]
        private Quaternion Rotation {
            get {
                return this.transform.rotation;
            }
            set {
                this.transform.rotation = value;
            }
        }
        
        [SaveableField(SaveField.FIELD_VECTOR_3)]
        private Vector3 Position {
            get {
                return this.transform.position
            }
            set {
                this.transform.position = value;
            }
        }
    }

We do this. We wrap some Properties around these fields. If you don't want to expose them in code,
make them private. Otherwise they might be handy to have anyway. If this is not how you like to do things, 
there's also a post-load event which you can listen to and get the stored position data from somewhere else. 
But I'll cover that later on.

Now. About the Animator reference. We can't put that into a save file.
But this reference is assigned from Unity and Unity seems to be perfectly capable of storing this.
For instance in prefabs. And here comes the workaround.

The SGS is actually able to load prefabs and project the stored data on these prefabs.
So if Player was on a prefab, the Animator reference exists on the prefab.
All we need to do is to discard the original Player prefab from the scene when loading and create a new one.
Put the stored data in. Done.

How exactly that works is part of yet another page.

This here concludes how to prepare your MBs for saving.