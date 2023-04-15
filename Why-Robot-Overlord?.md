Developing robots and programming is not easy.  Anything that makes it easier is a good thing.  Some great ways to make it easier are:

## Reduce the project management overhead.

Don't force developers to use a custom linux distro on a dedicated box.  Make package management and pre-requisites as easy as possible.

## Reduce the write-compile-run-test-repeat time

Waiting for compilation and program execution breaks concentration, which makes debugging much harder.
Java throws away the compile button completely and often lets developers change code without restarting the app.  

## Reduce the problem surface

There are areas in your code where mistakes could happen.  Make that area as small as possible and your search will be faster.  By leveraging existing code written by others and building on top of it, you only have to worry about your robot.  Not the graphics engine, not the GUI, just your specific robot stuff.

## Reduce the learning curve

Modern graphics engines use the *fixed function pipeline*.  To draw a triangle on the screen you need to make a buffer; fill the buffer with data; send it to the video card; write a shader in a *shader language* (that is different for each video card vendor!); and finally put all that together to get one triangle.  OpenGL 2.0 you write

    gl2.glBegin(GL2.GL_TRIANGLES);
    gl2.glVertex3d( 0, 0,0);
    gl2.glVertex3d(-2, 1,0);
    gl2.glVertex3d(-2,-1,0);
    gl2.glEnd();

You can do that without restarting the app!

## Reduce the obfuscation

Game engines like Unity do a wonderful job of making many things easier.  But they are opaque - you cannot see what is going on under the hood.  This means you have no control, no power, and no clue.  

https://www.youtube.com/watch?v=pW-SOdj4Kkk
