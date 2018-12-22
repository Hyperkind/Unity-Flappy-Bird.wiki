```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
//gives us access to Unity Scene Manager
using UnityEngine.SceneManagement;

public class GameController : MonoBehaviour
{

    public static GameController instance;
    public GameObject gameOverText;
    public bool gameOver = false;

    //Awake is called BEFORE start function
    void Awake()
    {
        //used to make sure only one GameController is running at any time
        if (instance == null)
        {
            instance = this;
        }
        else if (instance != this)
        {
            Destroy(gameObject);
        }
    }

    void Update()
    {
        //conditional to check if gameOver is true & flap is pressed
        if (gameOver == true && Input.GetMouseButtonDown(0)) {
            //loads new scene which is the current active scene
            SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex);
        }
    }

    //handles state of game, manages game over
    //called from bird script
    public void BirdDied()
    {
        //sets GameOverText to active
        gameOverText.SetActive(true);
        gameOver = true;
    }

}
```