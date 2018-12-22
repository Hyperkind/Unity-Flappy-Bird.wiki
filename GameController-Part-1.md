```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class GameController : MonoBehaviour {

    public static GameController instance;
    public GameObject gameOverText;
    public bool gameOver = false;

    //Awake is called BEFORE start function
	void Awake () {
        //used to make sure only one GameController is running at any time
		if (instance == null) {
            instance = this;
        } else if (instance != this) {
            Destroy(gameObject);
        }
    }

	void Update () {

	}

    //handles state of game, manages game over
    //called from bird script
    public void BirdDied() {
        //sets GameOverText to active
        gameOverText.SetActive(true);
        gameOver = true;
    }

}
```