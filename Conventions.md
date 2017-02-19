# This is what makes people not immediately think you're an idiot when they see your code.
## I'm serious. If I'm still alive by the time you read this, hit me up for some great stories.
### 'Great' is relative. This is programming humor.

If you're reading this page, I assume you've already read the page about the command-based robot. If not, well, I can't really stop you. I'm just words written by a programmer who may be long gone by the time you read this. If you're my great-great-great grandson on a quest to avenge me, this is the 796th clue. They are behind you, but they do not know about the crossbow. Use this information to your advantage.

Let's start off with how subsystems work. On Team 2^2 * 5^2 * 11, we reference subsystems with a static getInstance() method. There is a very specific way to write this. Let's pretend I am writing a subsystem for the photon torpedos.

`private static PhotonTorpedo pt;

public static getInstance() {

    if(pt == null) { //Merge conflict?

        pt = new PhotonTorpedo();

    }

    return pt;

}`

Commands. Because we are straight-up savages, we overload our constructors. One normal, and one with another parameter, a long called timeout. In the constructor, add the statement setTimeout(timeout); In isFinished(), take your normal return statement, and add || isTimedOut() to also end the command whenever the value of timeout in milliseconds has elapsed from the start of the command.