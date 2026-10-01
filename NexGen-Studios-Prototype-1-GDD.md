# NexGen Studios Prototype 1 Game Design Document

## Intro 
Our vision for this prototype is to test the limits of what is possible with perspective switching, in conjunction with careful platforming gameplay. We feel there is ample opportunity to explore creative level design using this concept, as some obstacles may be better tackled in 2D or 3D depending on the situation. In our prototype, players will pass through "pillars", which switch the camera's perspective from 2D to 3D, or vice versa. This switch will result in the level design quite literally opening up new dimensions, revealing roadblocks that might not have been present in the previous view. Players will have to find clever solutions to navigate these perspective-change challenges.

## Technology
- Game engine: Unity (v2022.3.62f3)
- Coding language: C#
- Assets: Unity Asset Store
- Repository host: GitHub

## Main Goals
Through our prototype, we wish to push ourselves by creating an interesting take on the platforming genre, testing our skills in perspective switching and platformer design. Though there have been plenty of platforming games that take place in either 3D or 2D, we aim to combine the two dimensions. Players will have to constantly adjust to the different perspectives, and each dimension will involve certain unique obstacles that the other lacks. We are trying to answer the question of if careful platforming (where players must avoid various obstacles) can have fun and creative level design through a perspective switching mechanic.

**We hope for players to feel clever and adaptable while solving perspective-based platforming puzzles in order to get to the end of our test level.**

## Code Break-Down

We coded our prototype on our own, without any existing source code. We did use a few resources however, including:

### **Sources for Scripting Animations**

https://docs.unity3d.com/6000.5/Documentation/ScriptReference/Animator.Play.html

https://discussions.unity.com/t/why-is-my-animation-animator-delayed/199181

https://docs.unity3d.com/6000.0/Documentation/Manual/class-State.html

https://discussions.unity.com/t/how-to-increase-animation-speed-using-a-float/250627

https://stackoverflow.com/questions/39524914/change-the-speed-of-animation-at-runtime-in-unity-c-sharp

https://discussions.unity.com/t/animator-random-delay-when-using-triggers/783101

### **Source for Locking Player Axes**

https://discussions.unity.com/t/how-to-lock-the-players-position-by-z/112010

### **Source for How to Use OnTriggerEnter**

(Applications of Game Engines (GAME-10009) Lab #3)

### **Code Snippets**

```C#
public bool spotted;

public void OnTriggerEnter(Collider collider)
{
    if (collider.gameObject.CompareTag("Player") == true)
    {
        spotted = true;
        SceneManager.LoadScene(0);
    }
}
```
**Spotlight Collision**

```C#
    public void HandleMovement(Perspective camera)
    {
        // Function to handle all player movement
        float horizontal = Input.GetAxis("Horizontal");
        float vertical = Input.GetAxis("Vertical");

        if (camera.swap)
        {
            vertical = Input.GetAxis("Horizontal");
            horizontal = Input.GetAxis("Vertical");
            transform.position = new Vector3(4, transform.position.y, transform.position.z);
        }
        else
        {
            horizontal = Input.GetAxis("Horizontal");
            vertical = Input.GetAxis("Vertical");
            transform.position = new Vector3(transform.position.x, transform.position.y, transform.position.z);
        }

            // Calculate movement direction of player
            moveDirection = new Vector3(horizontal, 0f, vertical).normalized;

        // If player is moving, apply acceleration
        if (horizontal != 0 || vertical != 0)
        {
            isMoving = true;

            // calculate acceleration
            moveSpeed += acceleration * Time.deltaTime;

            // Cap move speed
            if (moveSpeed > 8)
            {
                moveSpeed = 8;
            }
        }
        else
        {
            //Reset all acceleration if player stops moving

            isMoving = false;

            acceleration = 15f;

            moveSpeed = 2f;
        }

        // translate all player movement compenents into character controller
        transform.Translate(moveDirection * moveSpeed * Time.deltaTime);

        if (Input.GetKeyDown("space") && isGrounded)
        {
            moveSpeed -= 6f;

            Debug.Log("JUMP");

            rb.AddForce(Vector3.up * jumpSpeed);
        }
    }
    public void OnCollisionEnter(Collision collision)
    {
        if (collision.gameObject.CompareTag("Ground"))
        {
            isGrounded = true;
        }
    }

    public void OnCollisionExit(Collision collision)
    {
        if (collision.gameObject.CompareTag("Ground"))
        {
            isGrounded = false;
        }
    }
```
**Player Controller Movement**

```C#
    //If the player collides with a game object with the tag "2DSwitcher", call the CameraTransition2D function
    //and switch the swap variable to true, allowing for the 2D perspective axis lock to be applied.
    //If the player collides with a game object with the tag "3DSwitcher", call the CameraTransition3D function
    //and switch the swap variable to false, to ensure the 2D perspective axis lock does not stay active while in 3D.
    private void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.tag == "2DSwitcher")
        {
            Debug.Log("Switch2D");

            swap = true;

            CameraTransition2D(player);
        }
        else if (other.gameObject.tag == "3DSwitcher")
        {
            Debug.Log("Switch3D");

            swap = false;

            CameraTransition3D(player);
        }
    }

    //The 2D function will play the camera transition animation at 0.6x speed using the speed multiplier
    //affected by the float parameter transitionSpeed. The 3D function will play the camera transition animation
    //at -0.6x speed, so that the animation is reversed and the camera will return to its 3D view (behind the player character).
    //Using normalizedTime, the 3D transition plays the animation starting at the end (1.0f).
    public void CameraTransition2D(Movement player)
    {
        cameraTransition.SetFloat("transitionSpeed", 0.60f);
        cameraTransition.Play("CameraSmoothTransition", 0, 0.0f);
           
    }
    
    public void CameraTransition3D(Movement player)
    {
        cameraTransition.SetFloat("transitionSpeed", -0.60f);
        cameraTransition.Play("CameraSmoothTransition", 0, 1.0f);
    }
```
**Camera Transition Animation Trigger**

## Worldbuilding

>_"In the very near future, mega-corporations have been getting up to tomfoolery. One corporation in particular has stolen all the content on the Internet, and is now reselling that content at absurd prices. What greedy scalpers! The press is now swarming this corporation, known as GateKorper, in search of answers (and justice)._

>_The feud between the press and corporations has been ongoing for the past several years. In the beginning, the press was winning. They would send spies to place motion detectors in the offices' lights. If workers walked under those lights... The press would swarm them with questions, cornering them in the office and forcing them to surrender the corporations' biggest secrets. Lie-detecting microphones shoved a wedge into any lying or deceit the companies had planned, and so the beans would be spilt. Every. Single. Time. That is until..._

>_Today. GateKorper has covertly developed a countermeasure to the press. It's an experimental cloak device which allows the wearer to contort themselves into a paper thin body, rendering them invisible. The user can thin themselves out either vertically or horizontally, each option containing their own benefits and issues. When the wearer activates the cloak, their view will become distorted in strange ways. But GateKorper doesn't have time for testing. They need the secrets of how they caused this Internet ruckus covered up- quickly!"_

## Characters

>_"You play as Cleansington Camoflauge, an Internet archivist for GateKorper. Wait, you work for the big bad corporation...? Yep! But don't worry, Cleansington doesn't actually enjoy working here. He's just in it because he needs a job. Which begs the question: Why did the executives choose him of all people for this mission? Because of his name. They thought his surname is lucky..._

>_Cleansington is pretty indifferent to whether or not the secrets of GateKorper get leaked or not. He wouldn't get arrested- the executives would. Except there's a problem... The CEO of GateKorper has threatened to hack into Cleansington's computer and delete all the videos of his cat, Mr. Broom! Cat videos go for insane prices now that the Internet's been wiped! You could finally leave GateKorper and become a cat video dealer! All you need to do is do this one final task for the company, and you'll be free..."_

## Mechanic(s)

The core mechanic of our game is the camera swapping players can activate. To do this, players walk into a pillar with a trigger. Depending on what tag is applied to that pillar, the camera with either switch from 3D to 2D, or 2D to 3D. This is done through OnTriggerEnter, which triggers a camera transition animation to play. This animation will play regularly when transitioning to 2D, and will play in reverse when transitioning to 3D (using values 1 or -1 respectively for the animation speed multiplier). When transitioning to the 2D view, the player character's position will be locked on the X-Axis so they can no longer move within 3D space (they are locked to side scrolling movement).

To complement this perspective switch, there will be platforms that can or cannot be used depending on which view players are in. For example, if they are in 2D view, they can only access extremely thin platforms on the 2D plane, but not the 3D platforms further back in the level. If they are in 3D view, they cannot access the thin 2D plane platforms, but they can move around the 3D axis to maneuver towards platforms normally inaccessible in 2D.

As a final note, we have coded a 3D character controller, which players can control using WASD. They can perform a jump using the spacebar as well.

## Level Progression

The test level we built for our prototype aims to have a steady progression:

- The start of the level will involve an isolated intro to let players familiarize themselves with how the player character controls.
- Players will be introduced to basic platforming to get a better handle on movement.
- There will then be a basic introduction of the perspective switching mechanic, showing players the different views they can take on, as well as the movement restrictions of the 2D view.
- Lights/Kill Barriers that players must avoid will then be added into the mix.
- Light platforming puzzle elements will be introduced after this. This involves the specific platforms that are accessible or inaccessible in certain perspectives.
- The difficulty of challenges will gradually increase throughout the level from here.

### **Asset Sources**

[Skybox](https://assetstore.unity.com/packages/2d/textures-materials/sky/customizable-skybox-174576)

[Office Rooms](https://assetstore-fallback.unity.com/packages/3d/environments/sci-fi/free-sci-fi-office-pack-195067)

[Office Props](https://assetstore.unity.com/packages/3d/props/interior/office-pack-free-258600)

## Prototyping

This section of our document will be for archiving any ideas we had, and/or for explaining changes/decisions we made throughout the project:

### **Changed ideas:**

- We came to the conclusion that a smooth transition animation for the camera perspective switch is important to have. This transition makes the dimension switch less jarring for players, helping to give them a sense of space and position jumping from 2D to 3D and vice versa. (originally we had the perspective switch as more of a cut, from a 3D camera to a 2D orthographic camera, instead of a fluid transition using one camera)

- We changed the keyboard controls for when the player enters the 2D perspective. Although WASD works for 3D, it is very jarring trying to use W/S to move right or left in a side scrolling view. To fix this, we made is so that the 2D view requires players to move right or left using the D/A keys, which made for much more natural-feeling movement. 

- We locked the X-Axis on the player character when in the 2D perspective. It was fairly disorienting still having the ability to use the W/S keys to move in 3D space while in a 2D view, as there is little depth in the 2D perspective. Accidentally pressing W/S could also cause problems when trying to platform in 2D (by going behind or in front of platforms). By locking the player's X-Axis position, they can no longer accidentally move in 3D space while in the 2D perspective.

- We debated between whether the setting should be in an office or a mansion, but we ultimately went with an office due to the minimal, bland style being easier to prototype compared to a lavish mansion with more visual variety. 

- For some time, we were unsure whether the player would be avoiding lights or crowds of the press reporters. We ended up going with lights, as those were easier to implement and can be more easily telegraphed to the player. 

### **Scrapped ideas:**

- We had the idea to implement a photographer that would track the player's movement. If the player is caught standing still in the path of the photographer's lens, they are stunned by the flash of the camera. We did not have time to add this to our prototype unfortunately. 

- We had intended for the player to have the ability to disable lights, but we ran out of time to add this feature. 

### **Initial ideas:**

- 3D to 2D character concept (includes switching camera perspective)
- 2D light avoidance concept (stay in the shadows, avoid the light)
- 3D or 2D fog player-character concept (player controls a cloud of fog to obscure certain objects- they can do things like increase fog density, etc.)

For our prototype, we decided to combine the first two initial ideas we had into one. 

### **Concept Art & Progress Screenshots:**

<img width="744" height="634" alt="Character_Concept_Art" src="https://github.com/user-attachments/assets/a8b37a0a-d45d-4467-8cd9-aaa237186366" />

**Player Character Concept Art**


<img width="1398" height="437" alt="Level_Concept_Art" src="https://github.com/user-attachments/assets/6c1ec4af-83e5-49f9-aebe-36bab654d3c6" />

**Level Concept Art (showcasing 2D platforms)**


<img width="701" height="473" alt="Level_Prototype1" src="https://github.com/user-attachments/assets/8102e959-1729-4f32-9ab9-ba4f726959eb" />

**Unity Prototype Screenshot 1 (basic 2D/3D pillar triggers)**


<img width="1666" height="886" alt="Level_Prototype2" src="https://github.com/user-attachments/assets/391316b5-8dfd-46a7-a00c-7f9dfcbe99f4" />

**Unity Prototype Screenshot 2 (updated lighting and added spotlights to avoid)**
