# CLAUDE.md - Spatial Rendering for Apple Vision Pro

> **AI Assistant Guide**: This document provides comprehensive context for AI assistants working with this codebase.

## Project Overview

**Spatial Rendering** is a production-quality spatial rendering engine for Apple Vision Pro that demonstrates advanced visionOS development using low-level facilities (ARKit, Metal, Compositor Services) rather than RealityKit. The app allows users to scan their environment for flat surfaces, place a wooden block tower, and interact with it using hand tracking.

- **Platform**: visionOS (Apple Vision Pro)
- **Language**: Swift 5.9+, Objective-C++, Metal Shading Language
- **License**: Apache 2.0
- **Architecture**: Custom rendering engine with Entity-Component System

## Project Status

- **Active Development**: Yes
- **Production Ready**: Sample/Demo quality
- **Git Submodules**: Required (Jolt Physics dependency)

## Repository Structure

```
spatial-rendering/
├── App/                          # Application layer
│   ├── App.swift                 # SwiftUI app entry point
│   ├── SpatialScene.swift        # Main scene implementation
│   ├── Assets.xcassets/          # Asset catalog
│   ├── SpatialDemo-Info.plist    # App configuration
│   └── Entitlements.entitlements # Security permissions
├── Engine/                       # Core rendering engine
│   ├── SpatialRenderLoop.swift   # Frame loop orchestration
│   ├── SceneRenderer.swift       # Metal rendering engine
│   ├── MetalContext.swift        # Metal device/queue wrapper
│   ├── Entity.swift              # Scene graph system
│   ├── Material.swift            # Material system (PBR, Occlusion)
│   ├── Mesh.swift                # Geometry representation
│   ├── ARSessionManager.swift    # ARKit integration
│   ├── ARKitAnchorSupport.swift  # ARKit anchor adapters
│   ├── ARKitMeshSupport.swift    # ARKit mesh conversion
│   ├── Physics/                  # Physics integration
│   │   ├── PhysicsBridge.swift   # Physics abstraction protocol
│   │   ├── JoltPhysics.swift     # Jolt integration (Swift)
│   │   ├── JoltPhysics.h         # Jolt C++ header
│   │   └── JoltPhysics.mm        # Jolt C++ implementation
│   ├── Materials.metal           # PBR shader implementation
│   ├── Skinning.metal            # Skeletal animation shaders
│   ├── ShaderTypes.h             # Swift/Metal shared types
│   └── Bridging.h                # Objective-C bridging
├── SpatialRendering.xcodeproj/   # Xcode project
├── images/                       # Documentation images
└── README.md                     # User-facing documentation
```

## Key Technologies

### Apple Frameworks
- **CompositorServices**: Low-level spatial rendering via `LayerRenderer`
- **ARKit**: World tracking, plane detection, scene reconstruction, hand tracking, light estimation
- **Metal**: GPU rendering with reverse-Z depth, MSAA, foveated rendering
- **ModelIO**: USD/USDZ 3D model loading
- **SwiftUI**: App lifecycle and UI
- **Spatial**: Platform types (Point3D, Ray3D, Transform3D)

### External Dependencies
- **Jolt Physics** (git submodule at `ThirdParty/JoltPhysics`)
  - C++ rigid body physics engine
  - Wrapped via Objective-C++ bridge
  - Used for collision detection and dynamics simulation

### Rendering Features
- **Multiple render layouts**: Layered (most efficient), Shared (vertex amplification), Dedicated (2-pass)
- **PBR Materials**: Metalness/roughness workflow with IBL
- **GPU Skinning**: Vertex shader-based skeletal animation
- **Foveated Rendering**: When supported by hardware
- **Reverse-Z Depth**: 1=near, 0=far for improved precision
- **MSAA**: Up to 16x multisampling with resolve

## Architecture Patterns

### 1. Entity-Component System (ECS-like)
- **Entity**: Base scene graph node with transform hierarchy
- **Components**: Mesh, PhysicsBody, Skinner
- Entities form parent-child transform hierarchy
- Scene maintains flattened `flatEntities` array for traversal

### 2. Event-Driven Architecture
- `LockingQueue<Event>` for thread-safe event delivery
- Events: anchor updates, spatial input, hand tracking
- Update loop processes queued events each frame

### 3. Bridge Pattern
- `PhysicsBridge` protocol abstracts physics engine
- Enables swapping physics backends (currently Jolt)
- Similar pattern for platform-specific ARKit types

### 4. Protocol-Oriented Design
- `SceneContent` protocol for renderable scenes
- `FrameResourceProvider` for render targets
- `Camera` protocol for projection strategies
- `Material` base class with abstract shader functions

### 5. Singleton Pattern
- `MetalContext.shared` for global Metal resources

## Code Conventions

### Naming
- **Types**: `PascalCase` (SpatialScene, PhysicsBody)
- **Functions**: `camelCase` (updatePose, makeScene)
- **Properties**: `camelCase` (worldTransform, isHidden)
- **Protocols**: `PascalCase`, often describe capability (SceneContent, FrameResourceProvider)

### File Organization
- One main type per file (match filename to type name)
- Extensions for protocol conformance in same file
- Platform-specific code in `#if os(visionOS)` blocks
- Simulator workarounds explicitly marked with comments

### Code Style
- Comprehensive copyright headers (Apache 2.0)
- Guard statements for early returns
- Preconditions for invariant checking
- Explicit type annotations on protocol requirements
- `Sendable` conformance for concurrent types

### Metal/Shader Conventions
- Shared header between Swift and Metal (`ShaderTypes.h`)
- Function constants for conditional compilation
- Buffer indices defined as constants
- PBR functions prefixed by convention (F_Schlick, V_GGX)

## Critical Workflows

### Application Startup
```
@main SpatialApp.init()
  ↓
Initialize Jolt Physics (SRJPhysicsWorld.initializeJoltPhysics)
  ↓
Create ImmersiveSpace
  ↓
runRenderLoop() spawned as high-priority task
  ↓
ARSessionManager starts providers
  ↓
SpatialScene.makeScene() loads models
  ↓
SceneRenderer created with Metal pipelines
  ↓
SpatialRenderLoop.run() enters frame loop
```

### Frame Loop
```
LayerRenderer.queryNextFrame()
  ↓
Scene.update(deltaTime)
  - Process event queue
  - Update physics simulation
  - Update entity transforms
  ↓
LayerRenderer.queryDrawable()
  ↓
Query DeviceAnchor for head pose
  ↓
SceneRenderer.drawFrame()
  - Skinning pass (GPU vertex skinning)
  - Main pass (occluders → opaque → transparent)
  - MSAA resolve if needed
  ↓
Present drawable
```

### Hand Tracking Pipeline
```
ARSessionManager.queryHandAnchors(at:)
  ↓
HandAnchor events enqueued
  ↓
SpatialScene.handleHandAnchorEvent()
  ↓
HandEntity.updatePose(from:)
  - Updates 26-joint skeleton transforms
  - Updates finger tip collider (kinematic physics body)
  - Updates hand mesh skinning
```

### Physics Integration
```
Entity added to scene via didAddChild()
  ↓
PhysicsBridge.addEntity() creates Jolt body
  ↓
Each frame:
  1. Update kinematic bodies FROM entity transforms
  2. physicsBridge.update(timestep) simulates
  3. Update dynamic entity transforms FROM physics
```

### Tower Building Interaction
```
User pinches on detected plane
  ↓
Spatial input event → ray cast through physics world
  ↓
Hit plane entity
  ↓
SpatialScene.selectPlaneForPlacement()
  ↓
Create WorldAnchor at hit position
  ↓
buildTower() spawns 21 blocks (7 layers × 3 blocks)
  - Load USDZ models
  - Generate convex hull physics shapes
  - Attach to anchor entity
  - Physics simulation takes over
```

## Key Files and Their Roles

### Application Layer
| File | Purpose | Key Responsibilities |
|------|---------|---------------------|
| `App/App.swift` | Entry point | Initialize physics, create ImmersiveSpace, run render loop |
| `App/SpatialScene.swift` | Scene manager | Implement SceneContent, handle gameplay states (placement → playing) |

### Core Engine
| File | Purpose | Key Responsibilities |
|------|---------|---------------------|
| `Engine/SpatialRenderLoop.swift` | Frame loop | Orchestrate LayerRenderer, sync timing, update scene |
| `Engine/SceneRenderer.swift` | Renderer | Metal pipelines, draw calls, MSAA, layout management |
| `Engine/MetalContext.swift` | Metal setup | Device, queue, library singleton |
| `Engine/Entity.swift` | Scene graph | Transform hierarchy, mesh, physics body, skinning |

### Materials & Rendering
| File | Purpose | Key Responsibilities |
|------|---------|---------------------|
| `Engine/Material.swift` | Material system | Abstract base, PBR, Occlusion materials |
| `Engine/Materials.metal` | PBR shaders | Fragment/vertex shaders, lighting calculations |
| `Engine/Mesh.swift` | Geometry | Vertex buffers, submeshes, bounds |
| `Engine/Skinning.metal` | Animation | GPU vertex skinning |

### ARKit Integration
| File | Purpose | Key Responsibilities |
|------|---------|---------------------|
| `Engine/ARSessionManager.swift` | ARKit orchestration | Manage providers, anchor queries, event streaming |
| `Engine/ARKitAnchorSupport.swift` | Anchor abstraction | Platform-agnostic anchor types |
| `Engine/ARKitMeshSupport.swift` | Mesh conversion | ARKit mesh to engine mesh |

### Physics
| File | Purpose | Key Responsibilities |
|------|---------|---------------------|
| `Engine/Physics/PhysicsBridge.swift` | Abstraction | Protocol for physics backend |
| `Engine/Physics/JoltPhysics.swift` | Swift wrapper | Swift API for Jolt |
| `Engine/Physics/JoltPhysics.mm` | C++ integration | Objective-C++ bridge to Jolt |

## Development Setup

### Prerequisites
1. **Xcode 16.2+** with visionOS SDK
2. **Apple Vision Pro** device or simulator
3. **Git** with submodule support

### Initial Setup
```bash
# Clone with submodules (REQUIRED)
git clone --recursive --depth 1 <repo-url>

# Or if already cloned without submodules
git submodule init
git submodule update
```

### Building
1. Open `SpatialRendering.xcodeproj` in Xcode
2. Set your **Team Identifier** in project settings for code signing
3. Select Vision Pro device or simulator
4. Build and run

### Required Permissions
Configure in `App/SpatialDemo-Info.plist`:
- `NSWorldSensingUsageDescription` - For world tracking and spatial understanding
- `NSHandsTrackingUsageDescription` - For hand tracking

## Common Development Tasks

### Adding a New Entity Type
1. Create subclass of `Entity` in `Engine/`
2. Override `init(context:)` if custom initialization needed
3. Add to scene via `entity.addChild(newEntity)`
4. Scene graph automatically updates `flatEntities`

### Adding a New Material
1. Subclass `Material` in `Material.swift`
2. Override `vertexFunctionName` and `fragmentFunctionName`
3. Implement shader functions in `Materials.metal`
4. Add material-specific properties and `bindResources()`

### Integrating New Physics Shapes
1. Extend `PhysicsShape` enum with new case
2. Update `JoltPhysics.mm` to handle new shape type
3. Create shape in `createPhysicsShape()` switch statement
4. Test with dynamic and static bodies

### Adding ARKit Features
1. Add provider to `ARSessionManager.start()`
2. Create query method (e.g., `queryNewAnchors(at:)`)
3. Define event type in `SpatialEvent.swift`
4. Handle events in scene's `update()` method

### Modifying Rendering Pipeline
1. Create render pipeline descriptor in `SceneRenderer`
2. Define vertex/fragment functions in Metal
3. Bind resources in `drawFrame()`
4. Update `ShaderTypes.h` if adding new uniforms

## Testing and Debugging

### Simulator Limitations
- No hand tracking (requires hardware)
- No ARKit scene reconstruction
- Limited performance testing
- Plane detection may behave differently

**Recommendation**: Always test interactive features on hardware

### Debugging Metal Shaders
1. Enable **Metal Frame Capture** in Xcode scheme
2. Click camera icon in debug bar during runtime
3. Inspect pipeline state, buffers, textures
4. Use `printf()` in Metal shaders (view in console)

### Physics Debugging
- Jolt Physics runs in separate thread
- Check `PhysicsBridge` synchronization
- Verify body types (static/dynamic/kinematic)
- Use ray casting to debug collision shapes

### Common Issues
| Issue | Cause | Solution |
|-------|-------|----------|
| Build fails with "JoltPhysics not found" | Missing submodule | `git submodule update --init` |
| Black screen on launch | Metal pipeline error | Check Xcode console for Metal errors |
| Hand tracking not working | Simulator or missing permission | Test on device, check Info.plist |
| Physics bodies not colliding | Wrong body type or missing shape | Verify `PhysicsBody` configuration |
| Crash on anchor update | Thread safety issue | Use `LockingQueue` for events |

## Important Notes for AI Assistants

### When Making Changes

1. **Preserve Architecture Patterns**
   - Maintain separation between Engine and App layers
   - Use protocol-oriented design for abstractions
   - Keep physics backend behind `PhysicsBridge`

2. **Thread Safety**
   - ARKit updates run on background threads
   - Use `LockingQueue` for cross-thread events
   - Metal rendering on dedicated render thread
   - Physics simulation on separate thread

3. **Platform Compatibility**
   - Add `#if os(visionOS)` for platform-specific code
   - Provide simulator fallbacks where possible
   - Mark limitations in comments

4. **Performance Considerations**
   - Use ring buffers for per-frame allocations
   - Minimize pipeline state changes
   - Sort draw calls by material
   - Prefer layered rendering layout (most efficient)

5. **Code Style**
   - Add Apache 2.0 license header to new files
   - Use explicit type annotations on protocols
   - Guard for early returns
   - Preconditions for invariants

### When Adding Dependencies
- Prefer Swift Package Manager or git submodules
- Document in README.md
- Update build instructions
- Ensure visionOS compatibility

### When Modifying Shaders
- Keep `ShaderTypes.h` in sync with Swift structs
- Use `packed` alignment in C structs
- Test with Metal frame capture
- Document coordinate spaces (world, view, tangent)

### When Working with Physics
- Never access Jolt types directly from Swift
- All physics operations through `PhysicsBridge`
- Update bodies on physics thread
- Sync transforms carefully (kinematic vs dynamic)

### Red Flags (Avoid These)
- ❌ Direct Jolt C++ API usage from Swift
- ❌ Accessing entities from multiple threads without synchronization
- ❌ Creating Metal resources every frame
- ❌ Modifying scene graph during traversal
- ❌ Blocking render thread with long operations
- ❌ Breaking the Entity → Physics → Entity transform flow

### Green Flags (Good Practices)
- ✅ Using `LockingQueue` for events
- ✅ Ring buffers for per-frame data
- ✅ Pipeline state caching by material+vertex descriptor
- ✅ Sorting draw calls to minimize state changes
- ✅ Protocol abstractions for platform-specific code
- ✅ Explicit memory management (Metal buffers)

## Useful Commands

### Git
```bash
# Update submodules
git submodule update --remote

# Check submodule status
git submodule status
```

### Xcode Build
```bash
# Build from command line
xcodebuild -project SpatialRendering.xcodeproj \
           -scheme SpatialRendering \
           -destination 'platform=visionOS Simulator,name=Apple Vision Pro'
```

### Metal Shader Compilation
```bash
# Test shader compilation
xcrun -sdk xros metal -c Engine/Materials.metal
```

## Resources

- **Talk Recording**: [YouTube](https://youtu.be/vO0M4c9mb2E)
- **Slides**: [Speaker Deck](https://speakerdeck.com/warrenm/spatial-rendering-for-apple-vision-pro)
- **Jolt Physics**: [GitHub](https://github.com/jrouwe/JoltPhysics)
- **Apple Documentation**:
  - [CompositorServices](https://developer.apple.com/documentation/compositorservices)
  - [ARKit](https://developer.apple.com/documentation/arkit)
  - [Metal](https://developer.apple.com/documentation/metal)

## Contact and Contribution

This is a sample project for educational purposes. When contributing:
1. Maintain Apache 2.0 license compliance
2. Follow existing code conventions
3. Test on Vision Pro hardware
4. Document breaking changes
5. Update this CLAUDE.md if architecture changes

---

**Last Updated**: 2025-11-17
**Project Version**: Based on commit 1b57fc2
**visionOS Target**: 2.0+
