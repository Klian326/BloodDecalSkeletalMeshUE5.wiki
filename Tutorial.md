Welcome to the BloodDecalSkeletalMeshUE5 wiki!
In this tutorial I'll show you how to create and use wound / blood decals on a skeletal mesh.
Although using decals is not the most realistic nor accurate way to create wound effects on a Skeletal Meshes, it remains one of the most simple, quick and efficient ways to achieve this goal, mostly due to an [Engine limitation](https://forums.unrealengine.com/t/find-collision-uv-always-returns-zero-for-skeletal-meshes/378548/7?u=klian326), the [community is still working](https://forums.unrealengine.com/t/find-collision-uv-always-returns-zero-for-skeletal-meshes/378548/39?u=klian326) on a good solution to solve this problem. 


[Ryan Brucks](https://www.youtube.com/watch?v=Jz050a2OMXE) found a really interesting solution, further improved by [Tom Looman](https://www.tomlooman.com/unreal-engine-render-character-wounds/), but by admission of its own author:

_...but still I wasn’t happy about having a unique render target created for character (which can really add up if you’re making a horde shooter for example) and using the costly DrawMaterialToRenderTarget operation on every hit. I measured performance hits of 1.6-4.5ms on my GTX 850M (Notebook), which is huge, especially when it’s not in your control how many might happen in single frame. Remember that this effect is purely a cosmetic gimmick and shouldn’t be a major cost in our rendering budget._

## CustomDepth Pass with Stencil

***

_Decal without CustomDepth Pass and Stencil_

![image](https://user-images.githubusercontent.com/48155922/206943453-ec157e98-7c25-47cd-aeba-256b17a6ecc3.png)

***

_Decal with CustomDepth Pass and Stencil_

![image](https://user-images.githubusercontent.com/48155922/206943478-029b43a4-7fb0-478f-ba7f-7fefc03cb6bc.png)

***

## Decal Material

![image](https://user-images.githubusercontent.com/48155922/206943616-00c88aec-e7b9-4cab-80b6-4e30c12e37ec.png)

## Enable CustomDepth Pass with Stencil

![image](https://user-images.githubusercontent.com/48155922/206943650-4038c5c7-2c8b-4068-b60c-48dc809f3703.png)

_Project Settings -> Engine -> Custom Depth-Stencil Pass: Enabled with Stencil_

After editing this setting, [remember to restart the engine](https://forums.unrealengine.com/t/custom-stencil-filtering-for-dbuffer-decals/427974/5?u=klian326)!

Now, go to your character's Skeletal Mesh Component and check "RenderCustomDepthPass".
Set "CustomDepthStencilValue" to 1. ([See this for more information about Stencil](https://youtu.be/PiQ_JLJKi0M))

![image](https://user-images.githubusercontent.com/48155922/206943690-4257620a-9e3c-448c-ab6b-35b238f9d6ca.png)

## Trace function

This is the most simple trace operation you can do to correctly spawn a decal

![image](https://user-images.githubusercontent.com/48155922/206944032-85df00ba-9c07-42d7-bf11-4cbfebaad023.png)

Using "ApplyPointDamage"

![image](https://user-images.githubusercontent.com/48155922/206944657-35d96995-dcb8-4e69-bec0-c081994dc731.png)


## Results

![image](https://user-images.githubusercontent.com/48155922/206944057-339cf2b4-2307-481b-8dab-6443d53b5974.png)

![image](https://user-images.githubusercontent.com/48155922/206944072-a1682edb-c790-4da2-894d-62adb55d6d12.png)

## (Bonus) Limit number of decals on each mesh

![image](https://user-images.githubusercontent.com/48155922/206944143-42742c21-96f9-4395-a2a9-a8db218c928e.png)

