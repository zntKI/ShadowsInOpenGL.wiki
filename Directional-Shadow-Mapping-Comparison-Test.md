PHOTO

##  Brief Description

Shadows are a result of the absence of light due to occlusion ([Joey de Vries, LearnOpenGL](https://learnopengl.com/Advanced-Lighting/Shadows/Shadow-Mapping)). This, rather obvious, addition to the scene makes immense difference when it comes to realism and better spatial awareness.

To achieve it, there are two main steps:
1. One time, render the scene from the light's point of view while storing the depth values results into a shadow map/depth texture
2. Second time, render the scene again, but now as you would do normally - from the camera point of view, while comparing the current's fragment depth value with the one stored in the depth map to determine whether the fragment should be in shadow or not

To implement this solution, I relied mainly on [LearnOpenGL](https://learnopengl.com/)'s [Shadow Mapping](https://learnopengl.com/Advanced-Lighting/Shadows/Shadow-Mapping) tutorial and to further enhance the visual result I found a smart suggestion on how to improve PCF aliasing in this video: [How I Implemented Shadows in my Game Engine](https://www.youtube.com/watch?v=uueB2kVvbHo&t=265s), and applied it within the context of my solution.

**Evaluation Proposal**: Implement shadow mapping in OpenGL and compare the visual quality and performance using different values for percentage-closer filtering (PCF) and different depth map resolutions.

**Relevance**: Shadow mapping is a widely adopted technique in real-time rendering to create realistic and dynamic shadows in 3D environments ([Akenine-Möller, T., Haines, E., & Hoffman, N. (2018). Real-Time Rendering](https://www.realtimerendering.com/Real-Time_Rendering_4th-TOC_Preface_Intro_Bib_Index.pdf)). It is the primary shadow solution in modern engines like Unreal Engine ([Unreal Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/shadowing-in-unreal-engine?utm_source=chatgpt.com)), Unity’s Universal and High Definition Render Pipelines ([Unity Manual – Shadows](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition%4014.0/manual/Shadows-in-HDRP.html?utm_source=chatgpt.com)), and CryEngine ([CryEngine Docs](https://www.cryengine.com/docs/static/engines/cryengine-3/categories/1638401/pages/1605703)). Shadow mapping remains popular due to its efficiency, scalability with resolution and filtering techniques (e.g., PCF), and flexibility to support multiple dynamic light types, making it both a cost-effective and visually convincing choice for developers.

###  Comparing Depth Texture resolutions

For this test, it was tested the shadow map resolutions from low to high: 512×512, 1024×1024, 2048×2048, 4096×4096, 8192×8192; and the resulting performance from using sample amounts of 4, 8, 12 for each resolution.

All samples' length are within the [0, 2 * (1 / Texture_Size)] range due to a random offset being applied to each sample:

![Chart 1 image](https://github.com/zntKI/ShadowsInOpenGL/blob/main/Media/Chart1.png)

_The test was conducted in a rather simple scene with just a few cubes and only one directional light (hence the higher fps)_

### Analysis

Logically, the chart shows that with the jump in resolutions and samples used with them, the FPS drops. All resolutions seem to have a similar pattern in reduction of fps as the samples go up, whereas the 8192x8192 one has very similar fps values for all three sample amounts.
This clearly shows that as the texture resolutions get up to great amounts, the bottleneck stops being the samples themselves but the texture that needs to be processed.

The most intriguing part of the chart are the first two resolutions - 1024x1024 and 2048x2048, and in particular how close they are in results compared to the other two. When looking for the respective samples in both resolutions, we can see that they produce results that are within a hundred fps difference. Furthermore, it reveals a clear trend showing that with the growth in samples, the results become closer and closer until becoming almost identical at 12 Samples. This is a crucial finding since higher resolution textures generally tend to produce a lot better visual results - as you can see in the following images:

![Resolution comparison image](https://github.com/zntKI/ShadowsInOpenGL/blob/main/Media/ResComparison.png)