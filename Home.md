## 2 - Using the Actor Editor
* After you finished importing,the Actor Editor window in the FingTools tab become available.  
* In this window you can create and modify actor presets to be used by the ActorAPIs at runtime.  
![ActorEditor](https://github.com/user-attachments/assets/ec4f2e26-b139-4dce-9b89-d148eca0a8ad)

## 3 - Getting Started with the ActorAPI
* Now that you have some actor presets to use you can right click any GameObject in your scene and attach an ActorAPI to it.  
![PrefabContext](https://github.com/user-attachments/assets/9c214ebf-f995-4bec-bf04-fae8b258017d)

* With the ActorAPI attached and selected, in the inspector you can select one of the actor preset you created to be used.
![ActorPresetSelected](https://github.com/user-attachments/assets/a9689f1d-65ca-459f-9de8-4d7aa111c434)

## 4 - Using the ActorAPI in code
* Once you have a reference to the ActorAPI you can make call to interact with it.
* You can find more informations about the API in the Documentation.(Soon)

## Basic PlayerController example
This is an example of a basic PlayerController making use of the ActorAPI functionalities, you can copy this script and attach it to the empty gameobject holding the ActorAPI you just added. (The ActorAPI model need to be a child of a Gameobject at all time)

```C#
using UnityEngine;
using FingTools;

public class PlayerController : MonoBehaviour
{
    [SerializeField] private float _movementSpeed = 5f;

    private ActorAPI actorAPI;
    private Vector2 _movement;
    private bool movementLocked =false;

    private void Awake() {
        actorAPI = GetComponentInChildren<ActorAPI>();
    }

    private void Update()
    {
        _movement = new Vector2(Input.GetAxisRaw("Horizontal"), Input.GetAxisRaw("Vertical"));

        if(Input.GetKeyDown(KeyCode.Space))
        {
            movementLocked = true;
            actorAPI.PlayOneShotAnimation(OneShotAnimation.Punching,true,() => movementLocked = false);
        }
        if(Input.GetKeyDown(KeyCode.E))
        {
            actorAPI.EquipBodyPart(AccessoriesAssets.Accessory_01_Ladybug_01.ToString());         
        }
        if(Input.GetKeyDown(KeyCode.A))
        {
            actorAPI.RemoveBodyPart(CharSpriteType.Accessories);         
        }
    }

    private void FixedUpdate() 
    {
        if(movementLocked) return;
        if(_movement.magnitude > 0)
        {
            actorAPI.SetLoopingAnimation(LoopingAnimation.Walking);
            transform.position += new Vector3(_movement.x, _movement.y) * Time.fixedDeltaTime * _movementSpeed;
                    actorAPI.SetDirection
                    (
                        _movement.x > 0 ? CardinalDirection.E : 
                        _movement.x < 0 ? CardinalDirection.W : 
                        _movement.y > 0 ? CardinalDirection.N : 
                        _movement.y < 0 ? CardinalDirection.S : 
                        CardinalDirection.S
                    );        
        }
        else
        {
            actorAPI.SetLoopingAnimation(LoopingAnimation.Idle);
        }
    }
}

```