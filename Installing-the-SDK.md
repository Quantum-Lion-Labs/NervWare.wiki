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

## Logging in to Mod.IO
After installing the SDK package, you now need to log-in. NervBox mods are hosted on Mod.IO. An account is required to do so. Luckily this is easy to do through the welcome panel.

To log in:

From the welcome panel (if it is not visible go to the menu bar, choose NervWare > Welcome) enter the email that you wish to use for Mod.IO and click `Request Auth Code`. A code will be sent to your email, which you can then paste into the field to login. You will then be signed into the NervWare SDK.

![image](https://github.com/user-attachments/assets/1ff60c10-c63c-4124-9356-39df0d9c37b3)

## Project Settings Injection
Following log-in, the SDK needs to have some settings adjusted to match NervBox's. Open up the welcome panel again. Then click the `Inject` button next to `Project Settings Not Injected` to validate the project settings. This may take a moment.

![image](https://github.com/user-attachments/assets/9cce8ff3-adab-4ae0-bf6c-4b0decd77175)

Upon completion you will see a pop-up letting you know it validated successfully!

![image](https://github.com/user-attachments/assets/768d0d49-5258-4afe-899d-0b099f5460d8)

**You now need to restart your project to fully initialize the SDK. A prompt will appear allowing you to automatically do so.**

If you ever change a setting, and your mods are no longer behaving how you expect them to, you can always re-inject the project settings using the same button.

## What's Next
Congrats! You have now installed the NervWare SDK. You can now begin [creating your first spawnable.](https://github.com/Quantum-Lion-Labs/NervWare/wiki/Creating-a-Simple-Spawnable)

## Updating the SDK
If your SDK is out of date, you can update it through the Unity Package Manager.

Go to Window > Package Manager. Select the `In Project Category`

![image](https://github.com/user-attachments/assets/55f62a4f-07e5-4e3e-9f50-3acecd030b83)

There will be a Quantum Lion Labs sub-category. Click the `Update` button to check for SDK updates and update your project.

![image](https://github.com/user-attachments/assets/16ada3b4-4548-4858-8082-a3fc2e694c4c)