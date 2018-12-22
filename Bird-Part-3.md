```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Bird : MonoBehaviour
{

    public float upForce = 200f;

    private bool isDead = false;
    private Rigidbody2D rb2d;
    //create private variable for animator
    private Animator anim;

    void Start()
    {
        rb2d = GetComponent<Rigidbody2D>();
        //assigns animator component to anim on game start
        anim = GetComponent<Animator>();
    }

    void Update()
    {
        if (isDead == false)
        {
            if (Input.GetMouseButtonDown(0))
            {
                rb2d.velocity = Vector2.zero;
                rb2d.AddForce(new Vector2(0, upForce));
                //uses animator.SetTrigger to assign Flap state
                anim.SetTrigger("Flap");
            }
        }
    }

    void OnCollisionEnter2D()
    {
        isDead = true;
        //assigns Die state
        anim.SetTrigger("Die");
    }
}
```