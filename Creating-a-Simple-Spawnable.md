# Creating a Simple Spawnable

## Setting up a synced object
1. Acquire or make a model. Typically models used in NervBox are under 20k triangles. [Other information about model requirements here]

2. Create an empty GameObject, and name it whatever you want your spawnable name to be. This will be your spawnable root. Drag your model in as a child of this GameObject. This is done to allow you to scale your art without having to scale the root of the spawnable.

3. Beneath your spawnable root, create a new GameObject. Name it `Colliders`. Beneath this GameObject, create and add colliders for your model. [Best collider practices here]

4. Now that you have your model setup with colliders, it is time to add a rigidbody to make it have physical. Click on your spawnable root, choose Add Component -> Rigidbody. A rigidbody component will be added. In NervBox we typically use real-world masses for our spawnables, so it is a good practice to reference the real world version of your spawnable. Leave Interpolate to None and Collision Detection to Discrete unless you find that your spawnable is falling through the world in-game.

5. You now have a physics object, but it still needs to be synced over the network. To do this, add a Networked Interactable component to the spawnable root. If there are any child rigidbodies, add a Networked Interactable to each of those as well. Your object won't work properly without this!

## Optional Components
1. [Recommended] For your object to have impact sounds, take bullet hits, and be able to be stabbed, it needs to be tagged with NervBox's material system. To do this, add a MF Impact component to your spawnable root. From there to use NervBox's materials, check the Override Surface Type toggle. From there, choose a Surface Type Override. There are some other properties on the component, hover over them to see what they do.

2. If you want you object to deal damage when hitting an enemy or player, add a MF Collision Sender component. Within the component set your hit impact multiplier to determine how strong your object is. Typically a value between 0.5 to 5 is good.

3. If you want your object to be able to be grabbed from any location, add a Generic Grip component to the spawnable root. You can also selectively add these to individual colliders if you only want specific parts to be grabbed. [Notes about grips here]

4. If you want your object to be able to be holstered, add a Slottable Object component to the spawnable root. All references must be filled out: A primary grip must be assigned, this will be the grip that is required to be held before slotting. A start and end point must be defined as child objects of the slottable, in order to assist with positioning and rotating your object relative to the player's holster. You can click the `Add start and end points ` button to create them, but they must be positioned in the editor. The start and end points should line up with the long axis of your spawnable. For example, with a spear, you would put them on either end. The `Secondary Axis` field of the component should be perpendicular to your main axis. See the gizmos in the scene view to see how it aligns.

## Packaging your Spawnable
1. You are now ready to start packaging your Spawnable. To do this, create a folder within your project called `Prefabs`. Next, drag your prefab from the hierarchy into the `Prefabs` folder. This will create a prefab.

2. Now that you have your spawnable prefab, right click on it in the Asset Browser and choose `Create Mod Data`. A mod data scriptable object will be created. Within this data you can fill out information about your mod for uploading. For Mod Type, choose `Spawnable`. Under Mod Assets, you must assign a logo for your mod. You can use the `Generate Temp Logo` button to create a simple grey and black logo, but a logo that reflects your mod is encouraged!

3. Once you have your mod packaged and ready, you can begin building it. To build your mod, click the `Build Mod` button. Unity may ask if you wish to save your scene, choose yes. Unity will then begin packaging your mod, this may take a few minutes. Once completed, a pop-up will notify you when your mod is finished building.

4. After your mod has been packaged and given appropriate information, you can finally upload it to Mod.IO. To upload a mod, click the `Upload Mod` button. This will automatically zip-up and upload your mod. Once completed, a pop-up will notify you that your mod has been uploaded. You can check on your mod page by clicking the `Open Mod Page in Browser` option. For future updates of your mod, you will need to re-build and re-upload, but the data can stay the same. We recommend incrementing your mod version with each upload.