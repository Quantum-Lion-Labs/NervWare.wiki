## Setting up a synced object
Acquire or make a model. Typically models used in NervBox are under 20k triangles. In this example we'll be making a crowbar.

![image](https://github.com/user-attachments/assets/a31371b9-902b-42b1-93f6-41f451ddb97d)

Create an empty GameObject, and name it whatever you want your spawnable name to be. This will be your spawnable root. Drag your model in as a child of this GameObject. This is done to allow you to scale your art without having to scale the root of the spawnable.

![image](https://github.com/user-attachments/assets/0f772529-315a-43fd-bf55-2880a0b88346)

Beneath your spawnable root, create a new GameObject. Name it `Colliders`. Beneath this GameObject, create and add colliders for your model. We recommend using primitive colliders whenever possible, and avoiding mesh colliders with too many tris. 

![image](https://github.com/user-attachments/assets/2a93bad2-565b-4489-a51a-aae5e307300d)
![image](https://github.com/user-attachments/assets/23190912-3af9-4b04-be3c-17a652ffa602)

Now that you have your model setup with colliders, it is time to add a rigidbody to make it have physical. Click on your spawnable root, then in the inspector choose Add Component -> Rigidbody. A rigidbody component will be added. Now you need to set the mass of your object in kilograms. In NervBox we typically use real-world masses for our spawnables, so it is a good practice to reference the real world version of your spawnable. Leave Interpolate to None and Collision Detection to Discrete unless you find that your spawnable is falling through the world in-game.

![image](https://github.com/user-attachments/assets/90a3fd87-afb0-4e78-a963-af6f2ee5ced4)

You now have a physics object, but it still needs to be synced over the network. To do this, add a Networked Interactable component to the spawnable root. If there are any child rigidbodies, add a Networked Interactable to each of those as well. Your object won't work properly without this!

![image](https://github.com/user-attachments/assets/23fe9f5a-6262-459c-bd2d-66d55547bcd8)

## Grips
Currently we only are exposing the Generic Grip component, this allows you to grab the object from any location. More grips will be exposed in the near future, but may require updating between SDK versions.
To use a Generic Grip, add the component to either your Spawnable Root or specific colliders that you wish to be grabbable. In this example we'll add a generic grip to the handle of the crowbar.

![image](https://github.com/user-attachments/assets/22114636-d9bd-4b07-937b-5f4bb7d4888d)


## Other Components
### MFImpact 
[Recommended] For your object to have impact sounds, take bullet hits, and be able to be stabbed, it needs to be tagged with NervBox's material system. To do this, add a MF Impact component to your spawnable root. From there to use NervBox's materials, check the Override Surface Type toggle. From there, choose a Surface Type Override. Other properties on the component:
* Play Impact Sound - Disable this to prevent collision sounds on this object.
* Stab Override - If enabled, the object will always be able to be stabbed, regardless of its material.
* Override COM - Overrides the center of mass with a custom local value.
* Override Inertia Tensor - Overrides the inertia tensor with a custom local value.
* Override Surface Hardness - Whether to override the surface hardness from the assigned material. 
* Surface Hardness Override - The override surface hardness if desired.
* Is Multi Material Object - Check this to be able to use multiple materials on one object. 

![image](https://github.com/user-attachments/assets/a686cdf3-c422-48e0-a470-1f010dabc0b9)

### MF Collision Sender
If you want you object to deal damage when hitting an enemy or player, add a MF Collision Sender component. Within the component set your hit impact multiplier to determine how strong your object is. Typically a value between 0.5 to 5 is good.

![image](https://github.com/user-attachments/assets/6d400264-f927-4dfe-a269-f35194d02d24)

### Holstering/Slottable Object
If you want your object to be able to be holstered, add a Slottable Object component to the spawnable root. All references must be filled out: A primary grip must be assigned, this will be the grip that is required to be held before slotting. A start and end point must be defined as child objects of the slottable, in order to assist with positioning and rotating your object relative to the player's holster. You can click the `Add start and end points ` button to create them, but they must be positioned in the editor. The start and end points should line up with the long axis of your spawnable. For example, with a spear, you would put them on either end. The `Secondary Axis` field of the component should be perpendicular to your main axis. See the gizmos in the scene view to see how it aligns.

![image](https://github.com/user-attachments/assets/6a439a17-3c90-4276-9484-d74c30096b8c)
![image](https://github.com/user-attachments/assets/ead4b394-993b-43f8-893c-19088172e2e5)


## Packaging your Spawnable
You are now ready to start packaging your Spawnable. To do this, create a folder within your project called `Prefabs`. Next, drag your spawnable GameObject from the hierarchy into the `Prefabs` folder. This will create a prefab.

![image](https://github.com/user-attachments/assets/00ba18ed-f1ea-46e8-a88d-b962b1570527)

Now that you have your spawnable prefab, right click on it in the Asset Browser and choose `Create Mod Data`. A mod data scriptable object will be created. These mod data scriptable objects will always be created in the root of the project. They contain information about your mod and store persistent data so that you can update your mod if needed.
 
![image](https://github.com/user-attachments/assets/50b0f705-4380-474d-8c65-41135fc841cc)

Within this data you can fill out information about your mod for uploading. For Mod Type, choose `Spawnable`. Under Mod Assets, you must assign a logo for your mod. You can use the `Generate Temp Logo` button to create a simple grey and black logo, but a logo that reflects your mod is encouraged! More detail the better for other users!

![image](https://github.com/user-attachments/assets/372a97d2-83ed-47de-a615-4973f08c04de)

Once you have your mod packaged and ready, you can begin building it. To build your mod, click the `Build Mod` button on your mod data scriptable object. Unity may ask if you wish to save your scene, choose yes. Unity will then begin packaging your mod, this may take a few minutes. Once completed, a pop-up will notify you when your mod is finished building. 

![image](https://github.com/user-attachments/assets/e879983f-f8dc-4f44-9119-3234a27c1b80)


A window may open presenting you with information about addressables. You can safely close this. To hide this for future packages, go to Edit > Preferences > Addressables and turn off `Open Addressables Report after build`. 

![image](https://github.com/user-attachments/assets/2beddec5-7d5c-4c40-98f6-f955ee55a717)


## Uploading your mod
After your mod has been packaged and given appropriate information, you can finally upload it to Mod.IO. To upload a mod, click the `Upload Mod` button. This will automatically zip-up and upload your mod. Once completed, a pop-up will notify you that your mod has been uploaded. You can check on your mod page by clicking the `Open Mod Page in Browser` option. For future updates of your mod, you will need to re-build and re-upload, but the data can stay the same. We recommend incrementing your mod version with each upload.

![image](https://github.com/user-attachments/assets/52712ff1-68ef-471a-927d-15e5b8634d80)
![image](https://github.com/user-attachments/assets/297dfead-1db1-4c97-964d-9a9d76bcd189)
![image](https://github.com/user-attachments/assets/60abb3ad-c82d-4922-a59b-ea7a118516a5)

