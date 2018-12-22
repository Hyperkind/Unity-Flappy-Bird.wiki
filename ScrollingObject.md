```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class ScrollingObject : MonoBehaviour {

    private Rigidbody2D rb2d;

	// Use this for initialization
	void Start () {
        //saves Rigidbody reference to var
        rb2d = GetComponent<Rigidbody2D>();
        //sets velocity of rb2d to speed pulled in from GameController
        rb2d.velocity = new Vector2(GameController.instance.scrollSpeed, 0.0f);
	}
	
	// Update is called once per frame
	void Update () {
        //checks on update if game is over. If true, sets rb2d velocity to 0. This stops background
		if(GameController.instance.gameOver == true) {
            rb2d.velocity = Vector2.zero;
        }
    }
}
```