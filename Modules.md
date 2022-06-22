## Modules
* [ECS](#ecs)
* [assets](#assets)
* [graphics](#graphics)
* [input](#input)
* [networking](#networking)
* [fileManager](#fileManager)
* [client](#client)
* [assetServer](#assetServer)
* [editor](#editor)
* [runtimeServer](#runtimeServer)
## Pseudo Modules
* [runtime](#runtime)
* [utility](#utility)
* [config](#config)
* [tests](#tests)

## ECS
The beating heart of the engine. As performance is critical for any VR application I decided to create Brane Engine with a custom build entity component system. Entity Component Systems have been shown to significantly reduce the occurrence of cache misses on cpus with smaller caches, juristically increasing speed, and that's not even taking into account the use of smid operations. 

One hurdle I had to overcome while creating the engine was the fact that I want users to be able to define their own components, after compile time. This is not currently supported by any major ECS libraries, so I had to create my own. Fortunately I seem to have done a decent job and it's not incredibly slow. The system uses an archetype paradigm, with paged chunks for memory storage, and a custom build reflection system for creating components at runtime. 
### Performance 
In tests, there is one labeled `ForEachParellelTest`, this test serves a dual purpose. One, to make sure multithreaded for-each calls are working as intended. Second, to get a rough benchmark of speed. All it does is create a specified number of entitles, add a single component to each that contains a uint64 and then measure how long it takes to iterate over all the entities and set that variable. After some recent optimizations, these are the current benchmarks for speed.
```
Processor: Ryzen 7 3700X
-----------------------------
Debug mode
=============================
Number of entities: 200,000
Single thread Foreach: 44ms
Multithreaded Foreach: 6ms
-----------------------------
Release mode
=============================
Number of entities: 20,000,000
Single thread Foreach: 1009ms
Multithreaded Foreach: 130ms
```
I tried to keep bumping up the number of entities in the release build until it hit about 1 second for the non-multithreaded Foreach, and we can see that the system is able to iterate over about 20 million entities a second. In a controlled environment with basically no processing happening in the actual loop so take it with a grain of salt. 

In the future, I would like to look into the possibility of using a raw function pointer instead of std::function to avoid its overhead, especially when we start jit compiling scripts. 
## assets
## graphics
## input
## networking
## fileManager
## client
## assetServer
## editor
## runtimeServer
## runtime
## utility
## config
## tests