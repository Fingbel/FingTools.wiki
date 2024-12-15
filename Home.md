## 1 - Importing Limezu characters
1. First click on the new FingTools tab and click on Importer -> Character Importer
![FingToolbar](https://github.com/user-attachments/assets/3e3cd929-0113-42a4-aac4-d6f33f8a5531)
2. Select the moderninterior.zip file you downloaded from [Limezu's itch.io](https://limezu.itch.io/moderninteriors)
3. Select the size of sprite you want to use
4. Click "Import Assets".  
![CharacterImporter](https://github.com/user-attachments/assets/3b845887-7f16-48c5-8149-c2ef0e30a8aa)  
(This process can take a while as the tool is unzipping/slicing/importing and building a SpriteLibraryAsset for every single entry)

## 2 - Using the Actor Editor
* After you finished importing,the Actor Editor window in the FingTools tab become available.  
* In this window you can create and modify actor presets to be used by the ActorAPIs at runtime.  
![ActorEditor](https://github.com/user-attachments/assets/ec4f2e26-b139-4dce-9b89-d148eca0a8ad)

## 3 - Getting Started with the ActorAPI
* Now that you have some actor presets to use you can right click any GameObject in your scene and attach an ActorAPI to it.  
![PrefabContext](https://github.com/user-attachments/assets/9c214ebf-f995-4bec-bf04-fae8b258017d)  
**IMPORTANT NOTE : The ActorAPI prefab object should always have a parent gameobject and never be the root object.**

* With the ActorAPI attached and selected, in the inspector you can select one of the actor preset you created to be used.
![ActorPresetSelected](https://github.com/user-attachments/assets/a9689f1d-65ca-459f-9de8-4d7aa111c434)

* By attaching a MonoBehaviour script on the parent of the ActorAPI gameobject, you just need to get a reference of the API and you can start making call to it. You can either make it a [SerializedField] and fill it via the inspector or grab it in code like this :
```C#
public class MyMonoBehaviourScript: MonoBehaviour
{
    
    private ActorAPI actorAPI;
    

    private void Awake() 
    {
        actorAPI = GetComponentInChildren<ActorAPI>();
    }
}
```
## 4 - Using the ActorAPI in code
* Once you have a reference to the ActorAPI you can make call to interact with it.
* You can find more informations about the API in the Documentation.(Soon)
* You can check an example of a PlayerController script using ActorAPI functionalities [Here](https://github.com/Fingbel/FingTools/wiki/Basic-PlayerController-script)
