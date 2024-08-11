Before you start using LethalLevelLoader, you will need to set up a Unity project. This guide requires you have a copy of the game installed on your computer.

## Installing Unity

If you don't already have it installed, download and install [Unity Hub](https://unity.com/download). If you don't have a Unity ID already, create one and log in.

Once Unity Hub is setup, click [here](unityhub://2022.3.9f1/ea401c316338) to install the correct version of the Unity Editor. After that installation is complete, move on to the next step.

## Creating the project

Open Unity Hub and click on the `New project` button.

![UnityHubNewProject](assets/UnityHubNewProject.png)

Scroll down in the list of templates until you find `High Definition 3D` and select it. You might also need to download the template.

> [!NOTE]
> If you have more than one version of the Unity Editor installed, make sure the right version (2022.3.9f1) is selected.

![alt text](assets/UnityHubTemplates.png)

Name your project and choose a location to save it. Leave `Unity Organization` and `Connect to Unity Cloud` as they are.

> [!NOTE]
> The final project will take upwards of 5 GB of disk space, so make sure the drive you choose has plenty of free space.

![alt text](assets/UnityHubCreateProject.png)

Finally, click on `Create project`. The process may take a few minutes, but afterwards you should be greeted with the Unity Editor.

![alt text](assets/UnityEditorStartup.png)

You can safely close the HDRP Wizard window and click on `Remove Readme Assets` to get rid of the clutter.

If you haven't used Unity before, now is a good time to familiarize yourself with the interface. You can find a good introduction in step one of [this video](https://youtu.be/XtQMytORBmM?t=233) (timestamped link). It uses a 2D project as an example, but the concepts are largely the same.

## Extracting vanilla assets

When making custom content, and especially moons, it's extremely helpful to have the vanilla assets available to reference/modify. This step will guide you through extracting the vanilla assets from the game files. By the end you will have a playable copy of the game inside of Unity.

### Prerequisites

Make sure you have the following installed:

- [Git](https://git-scm.com/downloads)
- [.NET SDK 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

---

Open the package manager by going to `Window > Package Manager`.

![alt text](assets/UnityEditorPackageManager.png)

Click on the `+` button and select `Add package from git URL...`.

![alt text](assets/UnityEditorAddGitPackage.png)

In the text field, enter the following URL:

```
https://github.com/nomnomab/unity-project-patcher.git
```

Then do the same but for the following (slightly different) URL:

```
https://github.com/nomnomab/unity-lc-project-patcher.git
```

After both packages are installed, close the package manager and go to `Tools > Unity Project Patcher > Configs > UPPatcherUserSettings`.

![alt text](assets/UnityEditorUUSettings.png)

In the inspector, set `Game Folder Path` to the location of your Lethal Company installation.

Finally, go to `Tools > Unity Project Patcher > Open Window` and click `Run Patcher`. Make sure to read through the dialogs and follow the instructions carefully. This process will take a while, but do stay at the computer to answer any prompts that may appear.

Once the patcher is done, you should see a new folder in the project called `LethalCompany`. Inside of it all of the game's assets will be located. Feel free to have a look around!

> [!TIP]
> To play the game in the editor, go to `LethalCompany/Game/Scenes`, double click on `InitSceneLaunchOptions` and press the play button at the top of your screen. Only LAN mode is supported in the editor.

## Adding LLL and dependencies

Go back to `Tools > Unity Project Patcher > Open Window` and click on `Install BepInEx`. This will download and install BepInEx into the project.

What remains is to download LethalLevelLoader's and its dependencies' DLLs and add them to the project. This is easiest done using a mod manager like [r2modman](https://thunderstore.io/c/lethal-company/p/ebkr/r2modman/) or [Gale](https://thunderstore.io/c/lethal-company/p/Kesomannen/GaleModManager/).

1. Create a new profile and install the latest version of LethalLevelLoader.

2. Launch the game (with mods) into the main menu and close it again.

3. Open the profile's folder. This is done in different ways depending on the mod manager:

   <details>
   <summary><b>r2modman</b></summary>

   Go to settings and click on `Browse profile folder`.
   ![alt text](assets/R2modmanBrowseProfile.png)

   </details>

   <details style="margin-bottom: 16px">
   <summary><b>Gale</b></summary>

   Go to `File > Open profile directory`.
   ![alt text](assets/GaleBrowseProfile.png)

   </details>

4. Navigate to `BepInEx/plugins` and copy the contents into the `Assets/LethalCompany/Mods/plugins` folder in your Unity project.

![alt text](assets/CopyDependencies.png)

Now you're all set up to start creating custom content for Lethal Company!

<style>
    img {
        max-width: 200px;
    }
</style>