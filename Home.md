## Links

- [Video Playlist](https://youtube.com/playlist?list=PLqlFiJjSZ2x1mrMpSQgYdRm8PyWRTg6He)
- [Source Code](https://github.com/zigurous/unity-super-mario-tutorial)
- [Discord](https://discord.gg/DdYyWVb)

## FAQs

- [Why not use a tilemap?](#why-not-use-a-tilemap)
- [Where can I find the grid reference for stage 1-1?](#where-can-i-find-the-grid-reference-for-stage-1-1)
- [Enemies do not face the direction they are moving](#enemies-do-not-face-the-direction-they-are-moving)
- [The camera is not transitioning underground after entering a pipe](#the-camera-is-not-transitioning-underground-after-entering-a-pipe)

---

### Why not use a tilemap?

Using a tilemap for level design does make the process of constructing the levels easier; however, it makes other aspects of the game more difficult to implement. I did use a tilemap for my first iteration of the game but as soon as I started scripting everything in the game, it become clear that a tilemap was only making the game much harder to make.

Frankly, Unity's tilemap system isn't very good if you want to have interactive, scriptable objects placed on a tilemap. For example, some of the blocks are animated when Mario hits them. There's no straightforward way to do this without jumping through some loopholes. I'm not saying it's not possible, but it becomes a lot harder and ultimately not worth it, in my opinion.

You cannot even attach a script to an object placed on the tilemap unless you install a tilemap "extras" package. I used this package in my Pacman tutorial, but I wanted to keep this tutorial as simple as possible, so I decided not to use a tilemap.

---

### Where can I find the grid reference for stage 1-1?

The reference image can be found here: https://github.com/zigurous/unity-super-mario-tutorial/blob/main/References/1-1%20Grid.png

![](https://github.com/zigurous/unity-super-mario-tutorial/blob/main/References/1-1%20Grid.png)

---

### Enemies do not face the direction they are moving

This was an oversight on my part since most of the enemies are symmetrical so you don't notice it, but this is not the case for Koopa. Only a couple lines of code are needed in the `EntityMovement.cs` script to fix the problem for all entities.

Add the following lines of code to the bottom of the `FixedUpdate` function:
```csharp
private void FixedUpdate()
{
    //...

    if (direction.x > 0f) {
        transform.localEulerAngles = new Vector3(0f, 180f, 0f);
    } else if (direction.x < 0f) {
        transform.localEulerAngles = Vector3.zero;
    }
}

```