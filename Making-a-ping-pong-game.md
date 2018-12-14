<p>
<h1 align=center><strong>Rubeus: Making a ping-pong game</strong></h1>
<p/>

<p align=center>
Created by SDSLabs with :heart: <br>
</p>

In this tutorial, we will be learning how to start with using Rubeus to make a simple ping-pong game.

### Goals
1. Setting up Rubeus
2. Setting up broCLI
3. Using let's to start a Rubeus project
4. Creating a ping-pong game
5. Testing your ping-pong game
6. Packaging and distributing your project

## 1. Setting up Rubeus
1. Follow [setup instructions](SETUP.md) to have a working copy of Rubeus on your machine. It may take a while to build all dependencies but hang tight! It will too, pass.
2. You may test the project by building and running in your development environment. You will get some errors saying that the compiler cannot find some `user_init.h` file. This is normal. You will have to set up a Rubeus project first to test run your game. This is where `broCLI` comes into play.

## 2. Setting up broCLI
1. Get the `broCLI` binary for your platform from [here](https://github.com/sdslabs/broCLI/releases).
2. Extract the compressed file to a convenient location. It doesn't matter where you extract broCLI.
3. Let broCLI know where your `Rubeus/RubeusCore/Game` folder is: 

**You may have to invoke broCLI using `./bro.exe` on Windows**
```shell
$ bro --config /__absolute path to where you cloned Rubeus__/Rubeus/RubeusCore/Game/
```
You will see something like this on success:

> bro > Config written successfully

4. Nice! broCLI now knows where to generate the Rubeus project files

## 3. Using broCLI to start a Rubeus project
1. Navigate to where the `bro` program exists.
2. Decide on a name for your game. We are going to use `ping_pong` for now. Now create a game by running:
```shell
$ ./bro creategame ping_pong
```
You will see this on success:

> bro > Creating 'user_init.h'...
<br>bro > Creating 'user_init.cpp'...
<br>bro > New game 'ping_pong' created at D:\CPP Projects\Rubeus Project\Rubeus\RubeusCore\Game\ping_pong


3. Now decide on a level name. If you expect to create a main menu for your game, you can just name your level as "main_menu". But for now, we are going to jump right into the main game. Let's call it `play_level`. Now generate a level by running:
```shell
$ ./bro.exe createlevel ping_pong play_level
```

You will get this on success:

> bro > New level 'play_level' created!
4. A ping-pong game needs two important types of objects, i.e. a ball and two paddles. Let us create a ball game object in our game:
```shell
$ ./bro.exe createobject ping_pong ball
```

You will see something like this:
> bro > New object 'ball' created!

Create a paddle game object by running:
```shell
$ ./bro.exe createobject ping_pong paddle
```

You will see this:
> bro > New object 'paddle' created!

Nice! Now all of our objects are in place. We are done with broCLI for now.

## 4. Creating a ping-pong game
1. Now that all of our objects and levels are in place, lets have a look at the file structure inside `/RubeusCore/Game`
```cpp
Game/
│   user_init.cpp
│   user_init.h  
│
└───ping_pong/
    │
    └───engine_files/
            level.play_level.cpp
            level.play_level.h
            object.ball.cpp
            object.ball.h
            object.paddle.cpp
            object.paddle.h
```
2. Open up the Rubeus directory/solution in your text-editor/IDE. We recommend Visual Studio on Windows and Visual Studio Code on Linux-like distributions. 

3. Open `user_init.cpp`. This is the file where you will be initialising all the game objects and levels that your game requires. You may also define your own functions here for future use. You may also remove the comments inside `user_init.cpp` for now.

4. Open `user_init.h`. This is the file which will contain all the declarations for your classes that extend the Rubeus game object classes, levels etc. You can also add your own helper function declarations here. Make Rubeus aware of your levels and objects by adding the following snippet to your `user_init.h` file:

```cpp
// Levels
#include "ping_pong/engine_files/level.play_level.h"

// Objects
#include "ping_pong/engine_files/object.ball.h"
#include "ping_pong/engine_files/object.paddle.h"
```
Good job! We are done with `user_init.h` for now. Let's move on to `user_init.cpp`

5. Create a string variable named `startupLevel` which tells Rubeus which level to load at startup (obviously).
```cpp
std::string startupLevel = "play_level";
```
Rubeus puts the responsibility of instantiating the levels and game objects entirely onto the user so as to give full control on with what properties objects and levels are created.

Let's instantiate our `play_level`:

```cpp
play_level * playLevel = new play_level("play_level");
```

You will see what we have done is that we have created a pointer to a heap-allocated object. We don't need to delete this object later because Rubeus will do that for us. *Yay!*

Let us also create our paddles:

```cpp
paddle * leftPaddle = new paddle();

paddle * rightPaddle = new paddle();
```

We do not need to delete these game objects later.

At this moment you will also see that we haven't provided any arguments to the contructors. Let's do that together now!
We recommend having the `RGameObject()` documentation open as you go through this section of the tutorial. Open [this](https://blog.sdslabs.co/Rubeus/html/class_rubeus_1_1_r_game_object.html#af7651813b93b5f305335f29f56fc23f0) in a new tab and see if you can come up with the initialisations. 

Once you are done with it, go on to initialise the `rightPaddle` and the `leftPaddle` objects. Use the `Tab` key at the documentation to search for class names like `ABoxCollider`, which you will be needing to provide a collider to your paddle.

> Quick primer on colliders: Colliders are specified areas on the screen which if collide a.k.a. overlap with another collider, will trigger the `onHit()` function of the game object that they are a part of. It is a way of emulating real-life collisions in a virtual environment. 

You will also need to look up the `Vector3D` struct inside the `RML` namespace.

You will most likely end up with a bunch of initialisations that look like this:
```cpp
paddle * leftPaddle = new paddle("left_paddle", "play_level", 0.0f, 0.0f, 0.5f, 3.0f,
				 "Assets/debug.png", true,
				 Rubeus::Awerere::EColliderType::BOX,
		           	 new Rubeus::Awerere::ABoxCollider(RML::Vector3D(0.0f, 0.0f, 1.0f),
	      		         RML::Vector3D(0.5f, 3.0f, 1.0f)),
				 true);

paddle * rightPaddle = new paddle("right_paddle", "play_level", 15.5f, 0.0f, 0.5f, 3.0f,
				  "Assets/debug.png", true,
				  Rubeus::Awerere::EColliderType::BOX,
				  new Rubeus::Awerere::ABoxCollider(RML::Vector3D(15.5f, 0.0f, 1.0f),															 
                                                                    RML::Vector3D(16.0f, 3.0f, 1.0f)),
				  true);

ball * Ball = new ball("ball", "play_level", 8.0f, 4.5f, 0.5f, 0.5f,
		       "Assets/debug.png", true,
	       	       Rubeus::Awerere::EColliderType::BOX,
		       new Rubeus::Awerere::ABoxCollider(RML::Vector3D(8.0f, 4.5f, 1.0f),
							 RML::Vector3D(8.5f, 5.0f, 1.0f)),
		       true);
```

Even if you didn't manage to get a similar result, just copy and paste and use our definitions for now.

Now take a deep breath and build your project. (Press F5 on Visual Studio or press the launch button on the Debug tab in Visual Studio Code, or use the build function in your text editor/IDE)

You will see that a window loads up with [this at first](https://ibb.co/KNKDHXz). But with time all your objects fall to the ground. This is because all objects have gravity enabled by default. Let's not do that for now. We will achieve this in the object files. Our job is done inside `user_init.cpp`.

6. Open `Game/ping_pong/engine_files/object.ball.cpp`. You will see mainly these functions already present there:

```cpp
#include "object.ball.h"               // This is a necessary header file inclusion so that this file is able to access the ball class

void ball::begin()
{
    // This function is called only once before is started
}

void ball::onHit(RGameObject * hammer, RGameObject * nail, const Rubeus::Awerere::ACollideData & collisionData)
{
    // This function is only called if the object has physics enabled 
    // and only when the collider of this object collides with another collider.
    // This function will remain empty for now.
}

void ball::tick()
{
    // This function is called once every frame.
}

void ball::onMessage(Rubeus::Message * msg)
{
    // This function will be of use later when v2.0 releases.
    // Just let this be empty for now.
}
```


