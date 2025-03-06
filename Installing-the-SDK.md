## Prerequisites
You will need Git for the Unity package manager to function properly. You can get Git [here](https://git-scm.com/downloads/). Default installation settings are fine. Some systems may have this pre-installed. 

## Installing Unity
You'll need Unity Hub and Unity version **6000.0.30f1**. 

You can get Unity Hub [here](https://unity.com/download).

Once Unity Hub is installed you can install the correct editor version by either visiting Unity's download archive or pasting this link into your browser's url: `unityhub://6000.0.30`. Once you see the `Install Unity 6` screen similar to below, follow the steps below.

![image](https://github.com/user-attachments/assets/5b34f788-5bf0-4b09-a122-0c4d09403e10)

## Required Modules
NervWare SDK mods needs a few modules to work properly, so in the installer, choose `Android Build Support` and `Windows Build Support (IL2CPP)`

![image](https://github.com/user-attachments/assets/33912521-a5f9-4c2f-880f-3172a51650cd)

![image](https://github.com/user-attachments/assets/14370a80-a507-42ff-b2ce-e22d7c1ec49e)

Everything else can be left unchecked. Press Continue to install Unity.

## Making the SDK Unity Project
Once Unity has finished installing, you can make your SDK project. In the `Projects` section of the Unity Hub, choose `New Project`

You can name the project whatever you'd like. You can also store the project wherever you like. The only requirements here are that you choose `Universal 3D Core` as your template project, and that the `Editor Version` is `6000.0.30f1`. This will ensure the render pipeline is setup correctly. Press `Create project` to continue.

![image](https://github.com/user-attachments/assets/5d691fa0-ecbe-48d7-a26f-a3725f7dd1ce)

After a small wait you should be presented with the Unity Editor. Now it is time to install the SDK.

## Adding the SDK Package

To add the SDK, go to Window > Package Manager to open the Package Manager. Click the `+` drop-down and choose `Install package from git URL...`. In that field, paste in the git URL of this repository:
```
https://github.com/Quantum-Lion-Labs/NervWare.git
```
![image](https://github.com/user-attachments/assets/524ae4ec-b7d4-4439-8f64-af554d059848)

Click `Install`. The SDK will now install. This may take a moment. A `Project Settings` window may open. You can safely close this.

## Project Validation
The SDK needs to have some settings adjusted, luckily there is an automated solution for that. Click on the newly added `NervWare` menu option and choose `Welcome`.
![image](https://github.com/user-attachments/assets/f3e2c530-f230-43ae-a71b-fa79a0f61916)

Click the `Validate` button next to `Validate Project` to validate the project settings. This may take a moment.

Upon completion you will see a pop-up letting you know it validated successfully!

![image](https://github.com/user-attachments/assets/768d0d49-5258-4afe-899d-0b099f5460d8)

**You now need to restart your project to fully initialize the SDK.**

**TODO: auto restart editor/fix saints field not working until editor restart for some reason**

**TODO: LOG-IN Window Needs a Redraw after Validation**


## Logging in to Mod.IO
The last project settings step to do after installation is to log in to Mod.IO within the project. This can be done from the Welcome panel as well.

To log in:

Go to NervWare > Welcome.

On the welcome screen, enter your email that you want to use for Mod.IO and click `Request Auth Code`. A code will be sent to your email, which you can then paste into the field to login. You will then be ready to make mods for NervBox!

![image](https://github.com/user-attachments/assets/f5cf606f-2531-401b-989f-d74d99bf4af9)

