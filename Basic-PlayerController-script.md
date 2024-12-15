## Basic PlayerController example
This is an example of a basic PlayerController making use of the ActorAPI functionalities, you can copy this script and attach it to the Gameobject holding the ActorAPI you just added (see [Here](https://github.com/Fingbel/FingTools/wiki#3---getting-started-with-the-actorapi) for more details. (The ActorAPI model need to be a child of a Gameobject at all time)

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