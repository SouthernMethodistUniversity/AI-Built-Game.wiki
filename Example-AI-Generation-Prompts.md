<img src="https://i.imgur.com/AoHXUwJ.png" width="300" height ="175">

[Link to game](https://simmer.io/@GH_ATSD/ai-built-game)

This game was built using Unity Game Engine.

# Scripting Prompts

## Scripting Prompt 1:
_write a player movement script for unity 2d using rigidbody_
## OpenGPT Output 1:
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PlayerMovement : MonoBehaviour
{
    public float speed = 10.0f;
    private Rigidbody2D rb;

    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    void Update()
    {
        float horizontalInput = Input.GetAxis("Horizontal");
        float verticalInput = Input.GetAxis("Vertical");

        Vector2 movement = new Vector2(horizontalInput, verticalInput);

        rb.AddForce(movement * speed);
    }
}
```
## Scripting Prompt 2:
_write unity script to reload level on key press r_

## OpenGPT Output 2:
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class ReloadLevel : MonoBehaviour
{
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.R))
        {
            SceneManager.LoadScene(SceneManager.GetActiveScene().name);
        }
    }
}
```
# Art Prompts

## Stable Diffusion Prompt 1:
_2d video game character sprite_
## Stable Diffusion Output 1:
![Sprite of Player](https://i.imgur.com/cpAW5ze.png) 

## Stable Diffusion Prompt 2: 
_2d video game grass platform_
## Stable Diffusion Output 2:
![Platform with Grass](https://i.imgur.com/H4XQLGr.png) 
