<p>
<h1 align=center><strong>Rubeus: Message System</strong></h1>
<p/>

<p align=center>
Created by SDSLabs with :heart:
</p>

Rubeus Message system is an attempt to add asynchronous control to the engine. This is currently in development and will be released in v2.0. However you can see reminiscents of this system in Rubeus v1.0, which will later make up the entire Messaging system.

## Jargon

To be added in v2.0. Allows asynchronous requests to be passed inside the engine without overlapping resources.

## Contributor's Guide

All message systems are in place. Every component has an `onMessage()` function that handles all messages sent to that particular component. Rubeus uses Boost.Any to emulate payloads with the messages. We encourage you to delve into the source code and see how exactly some components handle messages and how the message system handles messages delivery.