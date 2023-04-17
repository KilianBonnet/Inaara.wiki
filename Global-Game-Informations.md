# Inaara
## Authors
- [LE BIHAN Léo](https://github.com/LeBihanLeo)
- [BUQUET Antoine](https://github.com/antoinebqt)
- [BONNET Kilian](https://github.com/KilianBonnet)
- [IMAMI Ayoub](https://github.com/AyoubIMAMI)
- [KARRAKCHOU Mourad](https://github.com/MouradKarrakchou)

## Known Issues
* Player collisions on movement can leads to collision problems. The issue comes form the PlayerMovement script that translate the rigidibody instead of giving it a speed and/or a force. If you're stuck: **Press "Escape" and reload the planet**.
* On planet 1, skipping the first dialogue (the quest giving one) and talking to the next NPC leads to a game crash. This issue comes from not checking if the quest was taken before doing the interaction. **A game restart will be required**.
* At the end of planet 1, sometimes you will not be able to go to the spaceship transition scene. In that case : **Press "Escape" and reload the planet**. The issue is still unknown.
* On the bridge on planet 1, you may encounter a null pointer exception when talking to "Team Low Poly". This error is fixed on the last version of the project. If you do not wish to update the project you only need to **unpause the game** on the editor.


## Run instruction
### Method 1 (recommended) - Pulling the .exe
Size : 375 MB
<br> 
Pulling the compiled binary is the easiest way to run the project without having to take care of project dependencies or handling heavy unused files.
At this moment the latest (Windows) binary can be downloaded at [this address](https://github.com/KilianBonnet/Inaara/releases).

### Method 2 (recommended) - Cloning the project
Size : ~ 8 GB 
<br>
In the case where you want to run the project on Mac or Linux, for instance, you may want to compile the project in a binary compatible with your OS. In that case, cloning the project at [this address](https://github.com/KilianBonnet/Inaara) is recommended. It will include all decencies and game configuration


### Method 3 (Not recommended) - Downloading the .unityasset file
Size : ~ 1 GB
<br>
This file should be served in the same directory as this README. 

#### What you will have
- Project codes
- Textures & materials
- Prefabs
- Scenes

#### What you will not have
- Key mapping
- Project light setting
- Dependencies
- Scenes configuration
- Physics collision matrix

#### Importing Dependencies
- Cinemachine : Open "Package Manager" and search for [Cinemachine](https://docs.unity3d.com/Packages/com.unity.cinemachine@2.8/manual/index.html).
- TextMeshPro : Open "Package Manager" and search for [TextMeshPro](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/manual/index.htmll).

#### Game Configuration
* On "Build Settings" : You should put all scenes in `./assets/scenes` in the "Scenes In Build" section.
* The game was designed to be played on a **16x9** (1920x1080) resolution.
* Create a Layer at index 6 and name it "Car". On "Project Settings/Physics" edit the "Layer Collision Matrix" and remove the Car/Car Collision. If you not do so, the game will still be playable. However, on the race at Planet 2 car may have collision behavior not handled by the code. 


## Assets
### Planet 1
#### Unity Prefabs
- https://assetstore.unity.com/packages/3d/characters/animals/mammals/free-chibi-cat-165490
- https://assetstore.unity.com/packages/3d/characters/animals/5-animated-voxel-animals-145754
- https://assetstore.unity.com/packages/3d/characters/creatures/alien-different-skins-and-glowing-sword-215878
- https://assetstore.unity.com/packages/3d/characters/be-kind-sim-149381
- https://assetstore.unity.com/packages/vfx/particles/petal-particles-cherry-petals-157869
- https://assetstore.unity.com/packages/3d/vegetation/trees/3d-low-poly-trees-unique-and-simple-209645
- https://assetstore.unity.com/packages/3d/environments/rope-bridge-3d-222563
- https://assetstore.unity.com/packages/tools/utilities/fence-layout-tool-162856
- https://assetstore.unity.com/packages/3d/characters/lowpoly-simple-house-117348
- https://assetstore.unity.com/packages/3d/environments/lowpoly-environment-nature-pack-free-187052
- https://assetstore.unity.com/packages/3d/environments/landscapes/lowpoly-environment-pack-99479

#### Characters ([Mixamo](https://www.mixamo.com/))
- Timmy
- Pupkinhulk L Shaw

#### Animations ([Mixamo](https://www.mixamo.com/))
- Standing Idle
- Weight Shift Idle
- Neutral Idle

### Planet 1 (Museum)
#### Unity Prefabs
- https://assetstore.unity.com/packages/3d/vehicles/air/rusty-plane-161892
- https://assetstore.unity.com/packages/3d/props/weapons/bone-weapon-12160
- https://assetstore.unity.com/packages/3d/environments/fantasy/horse-statue-52025
- https://assetstore.unity.com/packages/3d/props/egyptian-statue-of-a-male-figure-208808
- https://assetstore.unity.com/packages/3d/nefertiti-56818
- https://assetstore.unity.com/packages/3d/props/magic-lamp-9249

#### Characters ([Mixamo](https://www.mixamo.com/))
- Jolleen

#### Animations ([Mixamo](https://www.mixamo.com/))
- Standing Idle
- Happy Idle
- Running


### Planet 2
#### Itch.io
- https://niko-3d-models.itch.io/low-poly-futuristic-city-assets?download

#### Unity Prefabs
- https://assetstore.unity.com/packages/3d/characters/unity-chan-model-18705
- https://assetstore.unity.com/packages/2d/textures-materials/sky/urban-night-sky-134468
- https://assetstore.unity.com/packages/3d/props/megapoly-art-urban-props-217030
- https://assetstore.unity.com/packages/vfx/particles/polygonal-s-low-poly-particle-pack-118355
- https://assetstore.unity.com/packages/3d/props/arcade-machines-polypack-207908

#### Freesound.org
- https://freesound.org/people/Doctor_Dreamchip/sounds/511278/
- https://freesound.org/people/tosha73/sounds/580527/
- https://freesound.org/people/aUREa/sounds/498368/ 
- https://freesound.org/people/joshuaempyre/sounds/251461/
- https://freesound.org/people/plasterbrain/sounds/243020/
- https://freesound.org/people/Jerimee/sounds/527525/
- https://freesound.org/people/Azadaea/sounds/380779/
- https://freesound.org/people/LittleRobotSoundFactory/sounds/270333/


#### Other
- https://wallpapercave.com/retro-pixel-hd-wallpapers
- https://www.youtube.com/watch?v=cpeuGKT8r2Q

### Planet 3
### Planet 4
#### Unity Prefabs
- https://assetstore.unity.com/packages/3d/environments/sunny-village-lite-85199
- https://assetstore.unity.com/packages/3d/props/exterior/lowpoly-wells-68437
- https://assetstore.unity.com/packages/3d/characters/little-ghost-free-229325
- https://assetstore.unity.com/packages/3d/environments/free-low-poly-soaring-ruins-126379
- https://assetstore.unity.com/packages/3d/environments/hand-painted-nature-kit-lite-69220
- https://assetstore.unity.com/packages/3d/props/low-poly-ultimate-pack-54733

#### Freesound.org
- https://freesound.org/people/MusicByMisterbates/sounds/677436/
- https://freesound.org/people/Timbre/sounds/221683/




### Planet 5

### Spaceship
#### Unity Prefabs
- https://assetstore.unity.com/packages/3d/poly-planets-34894
- https://assetstore.unity.com/packages/3d/environments/sci-fi/lowpoly-spaceship-183012

#### Freesound.org
- https://freesound.org/people/PRINCEofWORMS/sounds/571647/
- https://freesound.org/people/vumseplutten1709/sounds/320529/

#### Other
- https://lpc.opengameart.org/content/space-skybox-1


### Home Screen & UI
#### Freesound.org
- https://freesound.org/people/ShadyDave/sounds/471510/
- https://freesound.org/people/Eponn/sounds/636652/
