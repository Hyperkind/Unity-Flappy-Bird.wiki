```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class RepeatingBackground : MonoBehaviour {

    private BoxCollider2D groundCollider;
    private float groundHorizontalLength;

	// Use this for initialization
	void Start () {
        //sets reference to BoxCollider2D component;
        groundCollider = GetComponent<BoxCollider2D>();
        //sets var to groundCollider size x
        groundHorizontalLength = groundCollider.size.x;
	}
	
	// Update is called once per frame
	void Update () {
        //checks if object has scrolled to full length to the left
		if(transform.position.x < -groundHorizontalLength) {
            RepositionBackground();
        }
    }

    private void RepositionBackground() {
        //creates new Vector2 var and sets position at end of current background
        Vector2 groundOffset = new Vector2(groundHorizontalLength * 2f, 0);
        transform.position = (Vector2)transform.position + groundOffset;
    }
}
```