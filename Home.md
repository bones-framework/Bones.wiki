Welcome to the Bones Framework wiki!

Bones Framework is a framework which aims to provide a stable, scalable, a more natural and efficient way for writing embedded systems.

Problems with embedded systems today

Embedded systems are by design systems with a predefined target in life.
And by following this line of thought we are faced with some hurdles and methodologies which are preacticed today for programming embedded systems that are flawed by design.

One obvious example is the amount of overhead which simple embedded systems introduce.

Usually in the most minimal system we usually want to write either code which is very hardware dependent not less often also with a tailored hardware which is barely portable (cost).
On the other there are really large RTOSes and powerful systems which are overkill and are obviously not cost effective.

A question which rises is "why not write platform dependent code since the code is used only once and is really tailored?". This assumption breaks when you want to scale, expand or enhance the hardware the code quickly becomes importable and too specific which requires much more work.

The goal of the project is eliminating this overhead by introducing a new firework which can serve as a minimal abstraction for your projects, aiming to run on any piece of hardware while exposing an easy to use API for writing and sharing user made modules which can be used freely by other projects. And therefore also eliminating the tremendous amount of code duplication.

What's new here? Why not use a tailored language like rust?
One of the most cool and main features of rust is the guaranteed safety and memory management features. However, in our view dynamic memory in the context of low level embedded systems is flawed.
As mentioned earlier, an embedded system in our view is more like a machine than a computer, one reflexo of this view is that the project doesn't even assume the existence of a MMU. Since ideally we believe that microcobtroller programs aren't created with the intent of changing dynamically and adapting to "unexpected memory", the same way a machine doesn't add parts to itself.
For more high-end embedded devices like the ones found in your smart phone or in cars, a more extensive programming environment is more appropriate.

Regarding target audience and devices
The main distinction here is between general purpose computers and goal tailored deterministic embedded systems like a thermostat or a microwave. We target the latter.

Design

We really like thinking of an embedded system as a machine or a skeleton. And therefore the design we've chosen is the one of a describing the program as a state machine which operates through signals which are chained, wrapped and defined by modules made by the user.
Signals are the main medium of communications between the different modules describing the peripherials. Which are used either as a general event which should be handled by some other module, or as an output data which should be chained and passed over as the input of another module, resembling a wire (we prefer the term nerve). Basically, signals are interrupts which are defined,.wrapped and submitted either directly to the system (invocation, blocking), or indirectly to a queue managed by a simple FIFS scheduler (queue, async).

A module lives in only one context which is the core context connecting all the modules and routing the signals from one module to another. 