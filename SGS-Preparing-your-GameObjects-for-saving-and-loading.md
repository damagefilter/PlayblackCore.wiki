Now comes, in my humble opinion, the most difficult part of handling save-games.
You have to prepare your GameObjects so that they fulfill 2 basic requirements.

* They must store all relevant data for reconstruction later on
* They must, after reconstruction behave the exact same as they did when saving them

That sounds trivial at first but it gets increasingly complicated with growing object complexity and usage of Unity code.
That doesn't mean you shouldn't use Unity code. It means you should decouple saveable code from Unity code, which is, as we discussed, inherently un-saveable for us.
I'll define "Unity code" again, just so we're on the same page.
It means the actual objects. MonoBehaviours, Sprites, Texture2Ds, AudioClips and so forth.

So [here](SGS-Preparing-your-MonoBehaviours-to-be-saved) we learned how to prepare the data we can save in many ways.
However, there might be some static data which we don't need to save because it will stay the same. Lets say meshes, materials and references to other GameObjects. In the editor, we usually create prefabs to have convenient access to
such combined data. The SGS can make use of this too. Imagine you have an "Enemy Soldier" prefab. That thing is super complex. There are many Unity references within the prefab to all sorts of things. Animators, Materials, references to instances of other MonoBehaviours. As discussed previously, we can't store these.

But Unity can. And that'll do the trick, basically. Be it a Prefab in your Resources folder or from an AssetBundle. SGS can use that and restore all your "Enemy Soldier" instances that were in the scene when saving, with all the references intact.

### Introducing SaveManager

`Playblack.Savegame.SaveManager` is the thing that knows how to serialize your data and how to get it back again.
Basically you put in on your Prefab, ideally on the root GameObject of it. And that's it. Upon a Save request it will read all components on all GameObjects up the hierarchy and extract the saveable data from saveable components. That's the ones you've prepared with the `SaveableComponent` and `SaveableField` attributes earlier.
They'll be put into an `IDataBlock` that is, in the end, written into a byte stream.

Here's how that thing looks like in-editor.

![](http://i.imgur.com/P97Tpi5.png)

You'll notice it has 2 fields available. "Asset Bundle" and "Asset Path". These should be used if the SaveManager belongs to a prefab. If it's part of an AssetBundle you can specify the AssetBundle name. (NOTE: Loading from AssetBundles currently only supports loading from AssetBundles that are already on disk in `Application.streamingAssetsPath`. [See here](https://github.com/damagefilter/PlayblackCore/blob/master/Game/Assets/AsyncAssetLoader.cs#L45))

If you omit the AssetBundle it will assume that you want to load a Prefab from Resources and takes the AssetPath to load from Resources. [See here](https://github.com/damagefilter/PlayblackCore/blob/master/Game/Assets/AsyncAssetLoader.cs#L61).

This way all the Prefab data remains intact even after loading.

Why is loading assets even necessary if the GameObjects is still in the scene, you might wonder.

Well it's necessary because they might NOT be.
Of perhaps you're loading into a scene which has, by default, 20 enemies. But the player already removed 15 of them in some way or the other. 

In order to restore only the state that was really saved, all GameObjects with SaveManager components on them are destroyed. Then re-created.

If this is not the behaviour you desire, you can implement a different save/load strategy. More on that later.

But this wraps up how to prepare your GameObjects.

TL;DR: Add SaveManager.