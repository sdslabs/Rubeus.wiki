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
3. Using broCLI to start a Rubeus project
4. Creating a ping-pong game
5. Testing your ping-pong game
6. Packaging and distributing your project

## 1. Setting up Rubeus
1. Follow [setup instructions](SETUP.md) to have a working copy of Rubeus on your machine. It may take a while to build all dependencies but hang tight! It will too, pass.
2. You may test the project by building and running in your development environment. You will get some errors saying that the compiler cannot find some `user_init.h` file. This is normal. You will have to set up a Rubeus project first to test run your game. This is where `broCLI` comes into play.

## 2. Setting up broCLI
1. Get the `broCLI` binary for your platform from [here](https://github.com/sdslabs/broCLI/releases).
2. Extract the compressed file to a convenient location. It doesn't matter where you extract broCLI.
3. Let broCLI know where your `Game` folder is: (You may have to invoke broCLI using `./bro.exe` on Windows)

```shell
$ bro --config
```

You will get something like this:

![](https://imgur.com/EkxolJ0)



