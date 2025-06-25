![Shadow Mapping demo image](https://github.com/zntKI/ShadowsInOpenGL/blob/main/Media/ShadowMapping.png)

##  Brief Description

Shadows are a result of the absence of light due to occlusion ([Joey de Vries, LearnOpenGL](https://learnopengl.com/Advanced-Lighting/Shadows/Shadow-Mapping)). This, rather obvious, addition to the scene makes immense difference when it comes to realism and better spatial awareness.

To achieve it, there are two main steps:
1. One time, render the scene from the light's point of view while storing the depth values results into a shadow map/depth texture
2. Second time, render the scene again, but now as you would do normally - from the camera point of view, while comparing the current's fragment depth value with the one stored in the depth map to determine whether the fragment should be in shadow or not

To implement this solution, I relied mainly on [LearnOpenGL](https://learnopengl.com/)'s [Shadow Mapping](https://learnopengl.com/Advanced-Lighting/Shadows/Shadow-Mapping) tutorial and to further enhance the visual result I found a smart suggestion on how to improve PCF aliasing in this video: [How I Implemented Shadows in my Game Engine](https://www.youtube.com/watch?v=uueB2kVvbHo&t=265s), and applied it within the context of my solution.

**Evaluation Proposal**: Implement shadow mapping in OpenGL and compare the visual quality and performance using different values for percentage-closer filtering (PCF) and different depth map resolutions.

**Relevance**: Shadow mapping is a widely adopted technique in real-time rendering to create realistic and dynamic shadows in 3D environments ([Akenine-Möller, T., Haines, E., & Hoffman, N. (2018). Real-Time Rendering](https://www.realtimerendering.com/Real-Time_Rendering_4th-TOC_Preface_Intro_Bib_Index.pdf)). It is the primary shadow solution in modern engines like Unreal Engine ([Unreal Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/shadowing-in-unreal-engine?utm_source=chatgpt.com)), Unity’s Universal and High Definition Render Pipelines ([Unity Manual – Shadows](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition%4014.0/manual/Shadows-in-HDRP.html?utm_source=chatgpt.com)), and CryEngine ([CryEngine Docs](https://www.cryengine.com/docs/static/engines/cryengine-3/categories/1638401/pages/1605703)). Shadow mapping remains popular due to its efficiency, scalability with resolution and filtering techniques (e.g., PCF), and flexibility to support multiple dynamic light types, making it both a cost-effective and visually convincing choice for developers.

_The following tests were conducted in a rather simple scene with just a few cubes and only one directional light (hence the higher fps):_

##  Comparing Depth Texture resolutions

For this test, it was tested the shadow map resolutions from low to high: 512×512, 1024×1024, 2048×2048, 4096×4096, 8192×8192; and the resulting performance from using sample amounts of 4, 8, 12 for each resolution.

All samples' length are within the [0, 2 * (1 / Texture_Size)] range due to a random offset being applied to each sample:

![Chart 1 image](https://github.com/zntKI/ShadowsInOpenGL/blob/main/Media/Chart1.png)

### Analysis

Logically, the chart shows that with the jump in resolutions and samples used with them, the FPS drops. All resolutions seem to have a similar pattern in reduction of fps as the samples go up, whereas the 8192x8192 one has very similar fps values for all three sample amounts.
This clearly shows that as the texture resolutions get up to great amounts, the bottleneck stops being the samples themselves but the texture that needs to be processed.

The most intriguing part of the chart are the first two resolutions - 1024x1024 and 2048x2048, and in particular how close they are in results compared to the other two. When looking for the respective samples in both resolutions, we can see that they produce results that are within a hundred fps difference. Furthermore, it reveals a clear trend showing that **with the growth in samples, the results become closer and closer until becoming almost identical at 12 Samples**. This is a crucial finding since higher resolution textures generally tend to produce a lot better visual results - as you can see in the following images:

![Resolution comparison image](https://github.com/zntKI/ShadowsInOpenGL/blob/main/Media/ResComparison.png)

In conclusion, the 2048x2048 texture resolution generally produces a higher quality result with minimal additional cost compared to the 1024x1024, and close to non when using higher amounts of samples like 12.

For all those reasons, I believe the 2048x2048 texture resolution choice is the most reasonable and preferrable out of all observed so far. Hence, we are going to further continue our comparisons using the 2048x2048 resolution: **SM2048 (Shadow Map 2048x2048)**.

## Comparing Wider Range of Sample Amounts with SM2048

For the following test, I am going to take advantage of SM2048 but now use Sample Amounts from 12 to 32 adding 4 each time, so: 12, 16, 20, 24, 28, 32, and again measure the average performance that each combination produces:

![Chart 2 image](https://github.com/zntKI/ShadowsInOpenGL/blob/main/Media/Chart2.png)

### Analysis

Looking at the chart, we can see that a logical reduction in FPS can be seen. This is expected as we use more sampling for each and every fragment per render.

However, what's interesting is the fashion in which the FPS drops. Focusing on the first three sampling amounts, we can deduce that with every increment of sample amounts, there is an approximate of 100 FPS drop to the next one. This is a significant difference compared to the second region of the chart, where the average difference seems to be around 50 FPS between sample amounts.

Making sense of that and deciding the best sample amount, considering visual quality and performance, heavily depends on the given implementation. Therefore, in order to get to a conclusion, I will first briefly explain how I implemented my solution and why given samples amount would make more sense than others.

**Implementation:**

The way I thought of implementing a more advanced PCF solution was to generate 'sample amount' number of offset vectors that all have their origin at the current fragment position, but each points in a different direction depending on the overall number of offset vectors. This could be hard to understand by only reading it so please take a look at the first image:

<img src="https://github.com/zntKI/ShadowsInOpenGL/blob/main/Media/AdvancedPCFExplanation.png" alt="Advanced PCF Explanation image" width="400"/>
<img src="https://github.com/zntKI/ShadowsInOpenGL/blob/main/Media/AdvancedPCFExplanation2.png" alt="Advanced PCF Explanation 2 image" width="400"/>

In the second image you can see the process in action: what neighboring texels are sampled and how much influence does each of them has on the final shadow amount is determined by the amount of samples (a.k.a the density of the offset vectors).

Now, after gaining a basic understanding of how I have implemented my PCF algorithm, we can continue with the analysis and provide the visual result for each sample amount:

![Samples Amount Comparison image](https://github.com/zntKI/ShadowsInOpenGL/blob/main/Media/SamplesAmountComparison.png)

You may be wondering why even though we increase the sample amounts, the shadows get progressively less and less smooth. You can probably imagine that by using a higher amount of samples, like 32 for example, the density of the offset vectors increases drastically: 360/32=11.25 deg between each two. Furthermore, since texture resolution is limited by nature, with lower resolution textures (like the SM2048 we have right now) it may happen so that multiple offset vectors lead to sampling from the same texel of the texture multiple times. This, of course, is highly inefficient and resource-wasteful. 
A possible solution to this issue would be to use a higher resolution texture for these large sample amounts, and this would prevent most unnecessary sampling and bring back that smoothness around the shadow's edges, BUT obviously for additional performance cost.

Following these findings, we can safely assume that picking the right amount of samples to use for PCF is crucial for good performance and visual results. To try and put it shortly - **the higher the resolution of the texture, the higher amount of samples you would want to use**.

Take for example our SM2048 texture; since it is more of a middle-quality texture, we would want to search for sample values around the middle of our defined range (in our case [4, 32]). Taking into account the test results and visual outputs, I have decided that 12 samples work best with the SM2048 texture and setup I have - it achieves a nice balance between quality and performance. On the other hand, if we decide to use a lower-quality texture, like a 1024x1024 for example, we would inherently have to work with less texels. This means that having many samples is simply an overkill, whereas lower sample amounts are perfect for the job - they produce the best results (considering the lower quality of the texture overall) and are the most performance-friendly option.

## Conclusion

To sum up, shadow mapping is an extremely powerful and fun technique to fiddle with. After going deep into all tests, comparisons and analysis, I feel confident enough to assume I have gained a solid grasps of the concepts and techniques, so that I could give an overall recommendation that would suit most needs. For overall balance between performance and good visual quality, **I believe that using a 2048x2048 texture resolution with 12 samples is the best option**.

For further improvements, I would recommend looking into **Cascaded Shadow Mapping (CSM)** to achieve a more fine-tuned shadow mapping depending on the distance from the camera to a given shadow. I still haven't got to implementing it, but I will for sure do in the future as I can imagine the benefits it comes with.