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
The beating heart of the engine. As performance is critical for any VR application I decided to create Brane Engine using an entity-component system. Entity Component Systems have been shown to significantly reduce the occurrence of cache misses on CPUs with smaller caches, drastically increasing speed, and that's not even taking into account the use of SIMD operations. While planning out the engine I decided that I wanted it to be able to jit compile scripts to have them be as efficient as possible. This means that users also need to be able to define their own components after compile time. This is not currently supported by any major ECS libraries, so I had to create my own. Fortunately, I seem to have done a decent job and it's not incredibly slow. The system uses an archetype paradigm, with paged chunks for memory storage, and a custom build reflection system for creating components at runtime. 
### Performance 
In tests, there is one labeled `ForEachParellelTest`, this test serves a dual purpose. One is to make sure multithreaded for-each calls are working as intended. Second, to get a rough benchmark of speed. All it does is create a specified number of entitles, add a single component to each that contains a uint64 and then measure how long it takes to iterate over all the entities and set that variable. After some recent optimizations, these are the current benchmarks for speed.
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
In Brane Engine, Assets are everything. The only reason for this engine to exist rather than using a different one is its ability to asynchronously asset stream (and in the future, jit compile scripts). All assets are represented by an ID consisting of the server they originate from, and a hexadecimal number representing an unsigned 64-bit int. For example: `localhost/0000000000000F5F`. The idea behind this is that this allows assets to be pulled from any server, not just one at a time. Basically every single module here ties back to assets somehow. User-generated components are defined in ComponentAssets, Meshes are stored in MeshAssets, etc. 
Another core part of the asset system is assemblies. These are very similar to Unity's prefabs. They define a list of assets that they are dependent upon and a list of serialized entities that can be deserialized and injected into the entity component system.
There is also the (not yet unimplemented) chunk system. Chunks will include the functionality of assemblies but also represent locations in games. Each chunk also will store its relationship with other chunks. They will have a border defined by a simple mesh, that whenever crossed will trigger the loading or releasing of the appropriate LOD for the surrounding chunks. 
## graphics
The graphics system is built on top of Vulkan to allow us the highest possible optimization potential, but also to let us do cool things like mesh and texture streaming. 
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