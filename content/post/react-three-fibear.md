---
date: 2020-10-29
updated: 2027-01-01
slug: react-three-fibear
title: My take on react-three-fiber library
description: "So I decided to try out the react-three-fiber library, and it was... fun. I did enjoy the result, however the building process was a bit tiring. Let's dive deeper into that."
tags: [code]
image: /img/React-three-fibear/react-three-fibear.png
color: "#ffe3e0"
---

## Short Intro

So I decided to try out the *react-three-fiber* library, and it was... fun. I did enjoy the result, however the building process was a bit tiring. Let's dive deeper into that.

One heads-up before we start: I built this project in 2020 and the code below is from back then. Where things have changed since, I've added a short note. The biggest change is that *react-three-fiber* is now called [*@react-three/fiber*](https://r3f.docs.pmnd.rs/getting-started/introduction).

Firstly, you can check the project here:

➡️ https://thedevelobear.github.io/react-three-fibear/ ⬅️

The react-three-fiber library itself is great. It lets you build declarative scenes with re-usable components. Also, the render loop lives outside of React, so using React doesn't influence the performance in comparison to pure three.js.
You can use all the elements provided by three.js, like *meshes*, *geometries* or *materials*, but...

What bugged me was that the documentation was limited in comparison to what react-three-fiber lets you do. For example, you can easily use a GLTF object exported from e.g. Blender or Maya, you can even use a compressed Draco version, but you need to import the GLTFLoader or DRACOLoader from the *three/examples/jsm/loaders*, and it wasn't documented anywhere.
Unless you found it somewhere, it wasn't that easy to use it. (These days there's a whole [page about loading models](https://r3f.docs.pmnd.rs/tutorials/loading-models).)

One more thing is that three.js elements are accessed without import statements. That's because react-three-fiber is a React renderer, just like react-dom. React-dom turns `<div>` into a DOM element, and react-three-fiber turns `<mesh>` into `new THREE.Mesh()`. You'll see the examples later in this post.

Although the documentation lacked some key features, it was a blast to write a 3D scene in React and run it in the browser.

## My project
### Bear
I wanted to give 3D modeling a shot, so I downloaded Blender, watched a few tutorials and created a model of a bear. What a surprise... LOL 😂

I then exported it to GLTF, used Google's Draco encoder and compressed it to DracoGLTF. 
In order to use a DracoGLTF object in my scene, I needed to use a *useLoader* hook from react-three-fiber. It was as easy as that:

```jsx
const gltf = useLoader(
    GLTFLoader,
    "/DevelobearDraco.gltf",
    loader => {
      const dracoLoader = new DRACOLoader();
      dracoLoader.setDecoderPath("/draco-gltf/");
      loader.setDRACOLoader(dracoLoader);
    }
  );
```
In order to use the loader I also needed to add a decoder, as well as the object itself, to my public directory.

*Today: the `useGLTF` hook from [@react-three/drei](https://github.com/pmndrs/drei) sets up the Draco decoder for you, so you can skip this part.*

After loading my gltf object, I needed to render it to the scene. In order to do that, we need to render the primitives, meshes and materials ourselves.
Luckily, there is a library to help us with that — it's called *@react-three/gltfjsx* (now just [*gltfjsx*](https://github.com/pmndrs/gltfjsx)). It spits out a jsx component that we can use in the scene. The component structure depends on the object itself, so here's an example from gltfjsx:
```jsx
import React from 'react'
import { useLoader } from 'react-three-fiber'
import { useGLTF } from '@react-three/drei/useGLTF'

export default function Model(props) {
  const { nodes, materials } = useGLTF('/model.gltf')
  return (
    <group {...props} dispose={null}>
      <group name="Camera" position={[10, 0, 50]} rotation={[Math.PI / 2, 0, 0]}>
        <primitive object={nodes.Camera_Orientation} />
      </group>
      <group name="Sun" position={[100, 50, 100]} rotation={[-Math.PI / 2, 0, 0]}>
        <primitive object={nodes.Sun_Orientation} />
      </group>
      <group name="Cube">
        <mesh material={materials.base} geometry={nodes.Cube_003_0.geometry} />
        <mesh material={materials.inner} geometry={nodes.Cube_003_1.geometry} />
      </group>
    </group>
  )
}

useGLTF.preload('/model.gltf')
```

*Today: you import `useGLTF` straight from `@react-three/drei`.*

As you can see there's a camera, sun and cube object from the model. Using react-three-fiber we can extract the parts to different, re-usable components.
In my project, I've extracted all the parts to separate components.

### Camera

As for the camera, I've used a default camera from react-three-fiber with custom OrbitControls.

```jsx
const Controls = () => {
  const { camera } = useThree();
  const ref = useRef();
  useRender(() => ref.current.update());
  return (
    <orbitControls
      args={[camera]}
      ref={ref}
      enableZoom={false}
      enableKeys={false}
      minPolarAngle={Math.PI / 2.5}
      maxPolarAngle={Math.PI / 1.7}
      minAzimuthAngle={-Math.PI / 16}
      maxAzimuthAngle={Math.PI / 16}
      enableDamping
      dampingFactor={0.07}
    />
  );
};
```

I've adjusted polar and azimuth angles to limit the camera's rotation.

*Today: `useRender` is called `useFrame`, `enableKeys` is gone from OrbitControls, and the controls need `args={[camera, gl.domElement]}`. Or you can just use the ready-made `<OrbitControls />` from drei.*

### Environment and stars

At that point, I had a bear and camera movement done. I needed to create the environment.
I decided to place the bear in outer space, so the environment was quite easy to create. 

I created a black environment:

```jsx
const Environment = () => {
  return (
    <mesh>
      <sphereBufferGeometry args={[5, 10, 10]} attach="geometry" />
      <meshStandardMaterial color={0x000} attach="material" side={BackSide} />
    </mesh>
  );
};
```

*Today: three.js has removed `sphereBufferGeometry`, use `sphereGeometry` instead. You can also skip the `attach` props, because geometries and materials attach themselves.*

After that, I added stars with some movement — the code gets longer here, so feel free to check it in [my repo](https://github.com/thedevelobear/react-three-fibear/blob/master/src/components/Stars.js).

At that point the scene was only missing the logo and lighting, so I started to work on it.
The logo was as easy as creating a mesh with plane geometry and a meshPhongMaterial.

```jsx
    <a.group className="link"
      {...props}
      scale={[0.1 * size, 0.04 * size, 0.1]}
      {...spring}
      {...bindHover()}
      onClick={() => window.location.href = 'https://thedevelobear.com'}>
      <mesh
        args={[geometry, material]}
        position={[0, 1, -20]}
        receiveShadow
        castShadow
      >
        <planeGeometry ref={geometry} attach="geometry" />
        <meshPhongMaterial
          transparent
          ref={material}
          attach="material"
          map={logo}
        />
      </mesh>
    </a.group>
```

### Animations

As you can see, I've used {...spring} and {...bindHover()} spreads in the previous example — you may wonder why.
Those are used in order to create animations in my scene. Animations in react-three-fiber are created using *react-spring/three* and *react-use-gesture* libraries.
The *react-use-gesture* library is used in order to detect hover events on objects and *react-spring/three* is used for animations.

In order to animate objects in the scene, we need to use animated meshes from *react-spring/three*.
The example usage in my project looks like this:

```jsx
import { a, useSpring } from "react-spring/three";

 ...

  const [spring, setSpring] = useSpring(() => ({
    scale: [0.2, 0.2, 0.2],
    config: { mass: 3, friction: 40, tension: 800 }
  }));

  const bindHover = useHover(
    ({ hovering }) =>
      setSpring({ scale: hovering ? [0.25, 0.25, 0.25] : [0.2, 0.2, 0.2] }),
    {
      pointerEvents: true
    }
  );

 ...

  return (
    <a.group
      ref={group}
      {...props}
      {...spring}
      {...bindHover()}
      onClick={onBellyClick}
    >
```

*Today: these libraries are called [@react-spring/three](https://www.react-spring.dev) and [@use-gesture/react](https://use-gesture.netlify.app).*

### Lights and post-processing

Adding lights in react-three-fiber is easy too! You can create ambient lights, spotlights and point lights easily.

```jsx
const Lights = () => {
  return (
    <group>
      <ambientLight />
      <pointLight />
      <spotLight
        castShadow
        intensity={5}
        angle={Math.PI / 16}
        position={[10, 10, 10]}
        shadow-mapSize-width={4056}
        shadow-mapSize-height={4056}
      />
    </group>
  );
};
```

As for the post-processing, the situation gets complicated really quickly — especially considering the fact that I wanted to create a **noir** style in outer space.
I might write a separate blog post just about post-processing, shaders etc. in the future, but for now, you can [check how I did the effects here](https://github.com/thedevelobear/react-three-fibear/blob/master/src/components/Effects.js).

## End result

![The 3D bear scene floating among stars](/img/React-three-fibear/react-three-fibear.png)

Developing the whole thing took me the whole weekend (the coding itself of course - creating a bear took much more than that 😄), but I'm satisfied with the result!

Feel free to click around:

➡️ https://thedevelobear.github.io/react-three-fibear/ ⬅️

## Summary

As you can see, the process itself is quite complicated, but I must say it's very satisfying, considering that you can access the 3D scenes everywhere — even on mobile phones!
If you're interested in web development, and I guess you are if you're reading this blog post, you must try react-three-fiber. Despite its downsides and the amount of googling during development, it's one hell of a ride! You need to try it 😊

If you got that far in this blog post — thank you! It means so much to me! Keep having fun!
