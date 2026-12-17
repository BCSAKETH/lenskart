# 3D Recipes — Three.js & React Three Fiber

## Scene Setup Templates

### R3F — Full-Featured Scene
```jsx
import { Canvas } from '@react-three/fiber'
import { Environment, OrbitControls, Stats, Loader } from '@react-three/drei'
import { Suspense } from 'react'
import { EffectComposer, Bloom, ChromaticAberration } from '@react-three/postprocessing'

export default function Scene() {
  return (
    <>
      <Canvas
        camera={{ position: [0, 0, 5], fov: 60, near: 0.1, far: 1000 }}
        gl={{ antialias: true, alpha: true }}
        dpr={[1, 2]}
        shadows
      >
        <Suspense fallback={null}>
          <Environment preset="studio" />
          <SceneContent />
          <EffectComposer>
            <Bloom intensity={0.5} luminanceThreshold={0.9} />
            <ChromaticAberration offset={[0.0005, 0.0005]} />
          </EffectComposer>
        </Suspense>
        <OrbitControls enableZoom={false} autoRotate autoRotateSpeed={0.5} />
      </Canvas>
      <Loader />
    </>
  )
}
```

### Floating Object with Physics Feel
```jsx
import { Float, MeshDistortMaterial, Sphere } from '@react-three/drei'

function BlobShape() {
  return (
    <Float speed={2} rotationIntensity={0.8} floatIntensity={1.5}>
      <Sphere args={[1.2, 128, 128]}>
        <MeshDistortMaterial
          color="#6030ff" distort={0.4} speed={2}
          roughness={0.1} metalness={0.8}
          envMapIntensity={1.5}
        />
      </Sphere>
    </Float>
  )
}
```

### Interactive Particle System
```jsx
import { useRef, useMemo } from 'react'
import { useFrame } from '@react-three/fiber'
import * as THREE from 'three'

function Particles({ count = 5000 }) {
  const mesh = useRef()
  const positions = useMemo(() => {
    const pos = new Float32Array(count * 3)
    for (let i = 0; i < count; i++) {
      pos[i * 3]     = (Math.random() - 0.5) * 20
      pos[i * 3 + 1] = (Math.random() - 0.5) * 20
      pos[i * 3 + 2] = (Math.random() - 0.5) * 20
    }
    return pos
  }, [count])

  useFrame((state) => {
    mesh.current.rotation.x = state.clock.elapsedTime * 0.05
    mesh.current.rotation.y = state.clock.elapsedTime * 0.08
  })

  return (
    <points ref={mesh}>
      <bufferGeometry>
        <bufferAttribute attach="attributes-position" count={count} array={positions} itemSize={3} />
      </bufferGeometry>
      <pointsMaterial size={0.05} color="#ffffff" sizeAttenuation transparent opacity={0.8} />
    </points>
  )
}
```

### GLTF Model Viewer
```jsx
import { useGLTF, useAnimations } from '@react-three/drei'
import { useEffect, useRef } from 'react'

function Model({ url, animationName }) {
  const group = useRef()
  const { scene, animations } = useGLTF(url)
  const { actions } = useAnimations(animations, group)

  useEffect(() => {
    actions[animationName]?.play()
    return () => actions[animationName]?.stop()
  }, [animationName])

  return <primitive ref={group} object={scene} />
}
// Preload for performance
useGLTF.preload('/model.glb')
```

### Shader Material (Custom GLSL)
```jsx
import { shaderMaterial } from '@react-three/drei'
import { extend, useFrame } from '@react-three/fiber'

const WaveMaterial = shaderMaterial(
  { uTime: 0, uColor: new THREE.Color('#6030ff') },
  /* glsl */ `
    varying vec2 vUv;
    uniform float uTime;
    void main() {
      vUv = uv;
      vec3 pos = position;
      pos.z += sin(pos.x * 3.0 + uTime) * 0.1;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(pos, 1.0);
    }
  `,
  /* glsl */ `
    varying vec2 vUv;
    uniform vec3 uColor;
    void main() {
      gl_FragColor = vec4(uColor * (0.5 + vUv.y * 0.5), 1.0);
    }
  `
)
extend({ WaveMaterial })

function WavePlane() {
  const matRef = useRef()
  useFrame(({ clock }) => { matRef.current.uTime = clock.elapsedTime })
  return (
    <mesh>
      <planeGeometry args={[5, 5, 64, 64]} />
      <waveMaterial ref={matRef} />
    </mesh>
  )
}
```

### Scroll-Linked 3D Camera
```jsx
import { useScroll } from '@react-three/drei'
import { useFrame } from '@react-three/fiber'

function CameraRig() {
  const scroll = useScroll()
  useFrame(({ camera }) => {
    camera.position.z = 5 - scroll.offset * 3
    camera.position.y = scroll.offset * 2
    camera.lookAt(0, 0, 0)
  })
  return null
}
// Wrap Canvas: <ScrollControls pages={3}><CameraRig /></ScrollControls>
```

---

## Three.js Direct (Non-React)

### Responsive Renderer
```js
function onResize() {
  camera.aspect = window.innerWidth / window.innerHeight
  camera.updateProjectionMatrix()
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
}
window.addEventListener('resize', onResize)
```

### Raycasting (Mouse Interaction)
```js
const raycaster = new THREE.Raycaster()
const mouse = new THREE.Vector2()

window.addEventListener('mousemove', e => {
  mouse.x = (e.clientX / window.innerWidth) * 2 - 1
  mouse.y = -(e.clientY / window.innerHeight) * 2 + 1
})

function checkIntersects() {
  raycaster.setFromCamera(mouse, camera)
  const intersects = raycaster.intersectObjects(scene.children, true)
  if (intersects.length > 0) {
    intersects[0].object.material.color.set('#ff3030')
  }
}
```

### Cleanup (Always Do This)
```js
function dispose() {
  scene.traverse(obj => {
    if (obj.geometry) obj.geometry.dispose()
    if (obj.material) {
      if (Array.isArray(obj.material)) obj.material.forEach(m => m.dispose())
      else obj.material.dispose()
    }
  })
  renderer.dispose()
  renderer.forceContextLoss()
}
```
