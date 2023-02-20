# 1. Add icon
1. Find an item icon, save it to `Assets/Sprites/Icon`
2. At Inspector of the icon file, change `Texture Type` to `Sprite(2D and UI)`
<img width="270" alt="® Inspector" src="https://user-images.githubusercontent.com/109474525/220183026-1868823e-d884-4f1e-a6b5-2798caf3b16e.png">

3. Unity will ask you this, just click `Apply`
<img width="270" alt="Unapplied import settings" src="https://user-images.githubusercontent.com/109474525/220183045-412b46c6-53a2-4adf-ac20-ea232152fb89.png">


# 2. Add item script
1. Go to `Assets/Scripts/Objects/Item scripts/ItemDatabase` to create a new item script.
2. Right click to open the menu, go to `Create > Scriptable Object > Create New Item` to create a new item.
<img width="270" alt="Shader Vwrisnt Colscton" src="https://user-images.githubusercontent.com/109474525/220183155-830dcb71-e9fd-4c78-85ee-4436ad4fb201.png">

3. At the Inspector of the Item script, input Id, Name, Description(optional), and drag the icon sprite you just added into Icon.
<img width="341" alt="Glass Obj (item)" src="https://user-images.githubusercontent.com/109474525/220183180-b28f1ab9-9bec-4373-b51e-29a1a097f8fe.png">


# 3. Add 3D object
1. create or drag the object into the scene
2. Name the object
3. Go to `Assets/Scripts/Objects/Item` scripts to find `ItemController.cs`
4. Drag `ItemController.cs` to the Inspector of the object
<img width="326" alt="Item Controller (Script)" src="https://user-images.githubusercontent.com/109474525/220183201-97292c5a-28ad-426b-a8ab-98f653eed6d9.png">

5. Drag the item script you just created to the Item field (it’s in `Assets/Scripts/Objects/Item scripts/ItemDatabase` )
<img width="325" alt="Item Controller (Script)" src="https://user-images.githubusercontent.com/109474525/220183224-fe55c601-0b69-4d3a-9f6a-2cf205814ca7.png">

6. Drag the completed object into `Assets/Prefabs/Item Prefab/` to save it as a prefab. So you can add it easily next time!


# Complete!
Now you can run the game and test if click it would add the new item into the inventories

### Footnote
This is created by Sherry. For any question or issue about crafting and items, please feel free to let me know. Even you just want a walkthrough, we can also do that ૮ ・ﻌ・ა
