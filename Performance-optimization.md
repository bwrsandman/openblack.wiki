# Performance optimization

## Procedure
The following procedure will be used to optimize OpenBlack.

0. Determine the optimization goals.
1. Profile to determine bottlenecks.
2. Apply high-level optimizations(typically: those that reduce algorithmic complexity) to the bottlenecks.
3. Profile again.
4. Apply vectorization, GPGPU, and/or multi-threading, if applicable.
5. Profile.
6. Apply low-level optimizations.
7. Repeat steps 5 and 6 until time runs out.
8. Report.

## Optimization goals

My development platform is running the Linux kernel version 5.3.6 on Arch Linux. My screen has a 1920x1080 resolution running at 144Hz. My processor is an Intel Core i7-8750H @ 12x 2.2GHz and my graphics card is GeForce GTX 1070 with Max-Q Design. My system has 32 GB of DDR4 memory at 2666MHz and 2 TB of SSD.

I will be running OpenBlack in RelWithDebInfo configuration with the OpenGL backend at full screen resolution with vsync disabled. I am interested in the runtime performance on the main thread during the game loop. Mainly the perceived FPS of the game. For linear scaling, I will be focusing on the ms duration of one frame. The metric is taken from the loop in `Game::Run()`.

The displayed performance for each level is as follows:

| Level | Block Count | Submitted Draw Calls | Triangles | Frame Time |
|-------|-------------|----------------------|-----------|------------|
| 1     | 100         | 7701                 | 221550    | 9.30       |
| 2     | 138         | 6631                 | 255934    | 8.30       |
| 3     |  94         | 7639                 | 227450    | 8.61       |
| 4     | 149         | 5463                 | 217384    | 7.99       |
| **5** |  **187**    | **6475**             | **267226**| **9.97**   |
| T     |  63         | 2599                 |  99360    | 4.63       |
| **2P**|  **53**     | **2167**             | **93330** | **2.63**   |
| 3P    | 104         | 5919                 | 181674    | 7.81       |
| 4P    | 112         | 4473                 | 187628    | 4.95       |

From this table, the level 5 is clearly the level which is most affected by scene complexity (highest number of blocks, highest amount of triangles drawn and high number of draw calls) and the frame time of almost 10 ms shows.
By contrast, the 2P level having a lower scene complexity (lowest amount of blocks, draw calls and triangles) is running at 2.6 ms.

My first optimization goal is to have level 5 run at my screen's refresh rate, which means aiming for 7ms. My second optimization goal is to bring the rendering of level 5 as close to that of 2P as possible, around 3ms.

## Profiling bottlenecks

OpenBlack has a basic reporting of frames frequency and duration rendered with Dear ImGui[1]. While this is nice, it does not supply sufficient information about bottlenecks and how a frame's time is split up. I could use an external tool such as perf or Intel's Vtune to analyze hotspots but these external tools require running and stopping the application and tend to be better suited for low-level optimization. 

A better solution is adding an in-game profiler. To prevent too much of an observer's effect, I opted for a constant sized array for my profiler design, avoiding any dynamic allocation (e.g. maps, vectors). This means that any time recording must be unique and must be statically declared before hand. Since OpenBlack's passes are static, this is not a problem implementing.

Visualizing the data is done with ImGui Text for durations. For better perspective, a flame graph [2] would be ideal.
While many ImGui implementations of flame graphs widgets exist, there was none for which source was available. I took the time to write one of my own and publish it under an open source license [3].

Armed with this new widget, I profiled the game loop for both the CPU and the GPU frame.

![Hole in Frame](https://user-images.githubusercontent.com/1013356/67165925-0ae08200-f38b-11e9-930a-0eee5d2b8788.png)

As we can see, the CPU render loop is single-threaded and has a sync point with the GPU in `Render Frame` (7.680 ms). This is the lion's share of the loop so for the moment, we will ignore the other sections in the CPU frame.

In the GPU Frame which runs for about the same duration as `Render Frame`, we have the passes running for under 2.5ms. There is a large missing section which seems to suggest that there's a synchronization issue.

The issue was actually from the rendering library, bgfx [4], which is missing vital information about CPU-GPU upload.
As it happens, the game is uploading updates to vertices on every frame.

![Filled in Hole](https://user-images.githubusercontent.com/1013356/67166083-a0304600-f38c-11e9-8c6d-73caec47e5c8.png)

The first optimization to be done is to eliminate this upload on each frame since geometry in these scenes are static. The vertex data should be uploaded once at scene load and left up for the rest of the rendering duration.

## Optimization: Eliminating Vertex Upload

# References

* [1] https://github.com/ocornut/imgui
* [2] http://www.brendangregg.com/flamegraphs.html
* [3] https://github.com/bwrsandman/imgui-flame-graph
* [4] https://github.com/bkaradzic/bgfx