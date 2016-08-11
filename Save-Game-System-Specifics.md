### Here's a quick break-down of how the save system works in general.

First: It's based on protocol buffers wire format. So the save data generated is an array of bytes that can be written to disk (or pushed to a cloud service, whatever).
It uses the protobuf-net library written by Marc Gravell

#### How Saving works

As the smallest existing unit of save-data there is the `IDataBlock`. This interface can be implemented to represent any form of data. For describing how the save system stores things, we'll be going with the `SceneDataBlock` as a base for storing a whole scene state. It contains a list of `GameObjectDataBlock` objects describing serialized data for a whole `GameObject`. This, in the end, contains a list of `ComponentDataBlock` objects which describe the data of each component attached to a `GameObject`.
Each `GameObject` that is bound to be stored anywhere (in this case in a `SceneDataBlock`) needs to have a `SaveManager` component attached. You can save (and restore of course) prefabs, assets from asset bundles or loose gameObjects flying around in your scene.

So generally, the structure is pretty easy to read and understand in code.
One DataBlock into another until, in the end, one big datablock is written into a byte stream which is then used to put it these byte wherever you need them.


##### ComponentDataBlock
This piece of object contains data representing a single component on a `GameObject`.
You decorate your `MonoBehavior` objects with the `SaveableComponentAttribute` to signal that it contains data that needs serializing. Fields that need to be serialized must be decorated with the `SaveableFieldAttribute`, which describes how the data should be serialized. Decorated fields can be of any visibility.

Okay so, after processing there's a list in the `ComponentDataBlock` that contains information about serialized fields. That is: Their name, their type and their serialized content in byte form.

##### GameObjectDataBlock
This is the next level and TBC 