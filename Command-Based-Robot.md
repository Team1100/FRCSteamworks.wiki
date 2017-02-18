# What is command-based programming?

>"I quote the entirety of screensteps, and the wplilib javadocs"
>_-Thomas C. Hayden, 2017_

The command-based robot is how we do things here at team 0x44C. You may be asking yourself now, "Hey, what does that term mean? Why does he keep saying 'Command-Based Robot'? I really wish he stopped using the phrase 'Command-Based Robot' before telling me what it means! I don't know why, but I am suddenly compelled to say 'Command-Based Robot' again! 'Command-Based Robot'!"

Anyway, as a display of what programming is like, this is already defined, so I will give a pointer rather than a value. Use this [here](https://wpilib.screenstepslive.com/s/3120/m/7952/l/105519-what-is-command-based-programming) link.

Just kidding, of course I'm going to explain it; that's why they pay me the big bux. I am actually not paid, I'm just writing this purely for your benefit. The links is helpful too. All of screensteps is.

The basic concept is that we consider the robot as a bunch of subsystems that work together, and are actuated by special objects called commands. Some subsystem examples could be the drive train, the shooter, the elevator, the pneumatics, etc. If you're anything like me, you like using threading in your code. Don't do that, use a subsystem instead.