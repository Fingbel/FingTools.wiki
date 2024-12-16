## Basic PlayerController example
This is an example of a basic PlayerController making use of the ActorAPI functionalities, you can copy this script and attach it to the parent Gameobject holding an ActorAPI model prefab. (see [here](https://github.com/Fingbel/FingTools/wiki#3---getting-started-with-the-actorapi) for more details.) 

```C#
using UnityEngine;
using FingTools;

public class PlayerController : MonoBehaviour
{
    private ActorAPI actorAPI; // Our reference to the ActorAPI, here we grab it from the child object in Awake but it can also be assigned in the inspector

    [SerializeField] private float _movementSpeed = 5f;
    private Vector2 _movement;
    private bool movementLocked = false;

    private void Awake() {
        actorAPI = GetComponentInChildren<ActorAPI>();
    }

    private void Update()
    {
        _movement = new Vector2(Input.GetAxisRaw("Horizontal"), Input.GetAxisRaw("Vertical"));

        //This show how to play a one shot animation
        //You can pass a bool to prevent any other animation from being played 
        //You also can pass an Action to be executed when the animation is complete ,here it is used to unlock the movement after the animation is complete
        if(Input.GetKeyDown(KeyCode.Space))
        {
            movementLocked = true;            
            actorAPI.PlayOneShotAnimation(OneShotAnimation.Punching,true,() => movementLocked = false);
        }

        //This show how to change an actor body part, you just need to pass the name of the part     
        //Enums containing the names of the assets are auto-generated at import so you can use them directly like so   
        if(Input.GetKeyDown(KeyCode.E))
        {
            actorAPI.EquipBodyPart(AccessoriesAssets.Accessory_01_Ladybug_01.ToString());         
        }

        //This show how to remove an actor body part
        //Beware that the body is the only body part that cannot be removed, use SetBodyPart directly instead if you want to change it
        if(Input.GetKeyDown(KeyCode.R))
        {
            actorAPI.RemoveBodyPart(ActorPartType.Accessories);         
        }
    }

    private void FixedUpdate() 
    {
        if(movementLocked) return;
        if(_movement.magnitude > 0)
        {
            //Here is how to set a looping animation (walking in this case)
            actorAPI.SetLoopingAnimation(LoopingAnimation.Walking);
            transform.position += new Vector3(_movement.x, _movement.y) * Time.fixedDeltaTime * _movementSpeed;
            
            //And here is how to set the actor's current direction, we use the _movement vector to determine the direction but we could also pass it directly like so :
            //actorAPI.SetDirection(CardinalDirection.N);            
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