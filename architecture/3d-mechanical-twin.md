# 3D Mechanical Twin: Importing Models and Binding Them to Circuits

> **Status: proposal / future work.** Nothing in this document is implemented yet.
> It records the design agreed in discussion so the work can be picked up later
> without re-deriving the reasoning. Audience: implementers and reviewers.

## Table of contents

1. [TL;DR](#1-tldr)
2. [Vision](#2-vision)
3. [Design principles](#3-design-principles)
4. [Terminology](#4-terminology)
5. [The problem this solves](#5-the-problem-this-solves)
6. [User experience: end-to-end flows](#6-user-experience-end-to-end-flows)
7. [The binding model](#7-the-binding-model)
8. [Binding data schema](#8-binding-data-schema)
9. [Joint types and parameters](#9-joint-types-and-parameters)
10. [Electrical-to-mechanical interface](#10-electrical-to-mechanical-interface)
11. [Kinematics: how parts actually move](#11-kinematics-how-parts-actually-move)
12. [Dynamics: when kinematics is not enough](#12-dynamics-when-kinematics-is-not-enough)
13. [Sensor reverse-bindings (pose → signals)](#13-sensor-reverse-bindings-pose-signals)
14. [Import pipeline for 3D models](#14-import-pipeline-for-3d-models)
15. [UI/UX design](#15-uiux-design)
16. [Runtime coupling with the simulator](#16-runtime-coupling-with-the-simulator)
17. [Integration with the current codebase](#17-integration-with-the-current-codebase)
18. [Worked examples](#18-worked-examples)
19. [Performance budget](#19-performance-budget)
20. [Phased roadmap](#20-phased-roadmap)
21. [Testing strategy](#21-testing-strategy)
22. [Alternatives considered](#22-alternatives-considered)
23. [Risks, limitations and open questions](#23-risks-limitations-and-open-questions)
24. [Security and abuse limits](#24-security-and-abuse-limits)
25. [Glossary](#25-glossary)
26. [Decision log](#26-decision-log)

---

## 1. TL;DR

Today the simulator is a 2D schematic editor: components are flat drawings,
wires connect pins, and firmware runs against component models. Things move
only as much as their 2D drawings animate (a servo horn rotates, an LED
glows). There is no physical object being actuated.

**The proposal:** let a user import a 3D model (glTF/GLB) of the thing they are
building — a robot, a robotic arm, a fan, a drawbridge, a toy car — place it in
a 3D viewport next to (or instead of) the 2D canvas, and **bind its moving
parts to circuit components**: a leg to a servo, wheels to a motor driver, a
rotor to a DC motor. When the simulation runs, pin voltages/PWM from the
circuit drive the 3D joints, so the imported model actually moves. Sensors can
bind in the opposite direction: joint angles and body pose feed back into
encoders, flex sensors, IMUs, ultrasonic rangers and line sensors, closing the
loop for robots that sense-and-react (including, eventually, a self-balancing
robot whose tilt is computed by a small physics twin and fed to its MPU6050).

Key decisions already made in discussion:

- **Kinematic-first.** Most mechanisms users build (hinges, wheels, arms,
  flaps, rotors) are chains of revolute joints driven by motors. Forward
  kinematics from motor commands to mesh transforms is deterministic, cheap,
  and needs no physics engine. Dynamics (inertia, gravity torque, collisions)
  are added per-joint only where needed; a full rigid-body engine (Rapier
  WASM) is a later, optional phase.
- **The schematic stays the source of truth for electricity.** Binding is
  metadata that references component instances already wired in the project.
  Rewiring the circuit never requires touching the 3D side, and vice versa.
- **No modelling skills required.** The user does not edit the 3D file in
  Blender to do the binding. They click a part in the 3D view, choose a joint
  type, pick the circuit component, map pins, jog-test it, done. Models with
  named parts (`wheel_left`, `arm_upper`, …) bind fastest, but unnamed models
  still work via click-to-create a joint pivot.
- **Built-in primitive models** (a simple balancing robot, a two-wheel rover,
  a robotic arm — assembled from Three.js primitives) ship with the feature so
  nobody needs a model file to try it.

Estimated browser feasibility: high. One robot + floor renders at 60fps on
modest hardware; the kinematics math is negligible; even Rapier WASM (if
adopted later) is a ~1–2 MB payload. The cost is integration engineering, not
runtime performance.

---

## 2. Vision

OpenHW Studio's promise is: *draw it, wire it, code it, watch it run — in the
browser, with the real firmware.* The 2D canvas already delivers the
"watch it run" part for electrical behaviour. The missing half of the promise
is mechanical: when a student builds the obstacle-avoiding robot (project 21),
the line follower (22), the parking system (24), the flex-sensor hand (26) or
the self-balancing robot (30) in our project catalogues, what they see today
is a static drawing of a chassis with wheels that never turn.

The 3D Mechanical Twin closes that gap:

- Import (or pick a built-in) 3D model of the physical build.
- Bind its moving parts to the components already in the schematic.
- Press Run. The firmware drives the motors; the model moves; sensors read
  the model's state; the loop closes.

The vision generalises far beyond the five catalogue robots. Anything a user
can draw as a schematic and model (or download) in 3D — a robotic arm, a
ceiling fan, a garage door, a drawbridge, a pump jack, a camera pan-tilt head,
a conveyor — uses the same three verbs: **import, bind, run**.

Non-goals (explicitly):

- Not a general CAD/3D editor. No modelling tools beyond binding gizmos.
- Not a photoreal renderer. Lighting/shadows exist to make motion readable,
  not to win beauty awards.
- Not a replacement for engineering-grade simulators (Webots/Gazebo/Isaac).
  We optimise for "student uploads a model, binds two wheels and a servo,
  sees their sketch drive it in five minutes", inside the tool they already use.

## 3. Design principles

1. **Schematic-first, model-second.** Users start from the circuit they know.
   The 3D side attaches to existing component instances; it never forks the
   electrical design into a second copy.
2. **Binding is metadata, not geometry editing.** Joints are records that
   reference scene-graph nodes by name/path. The imported file is never
   modified; re-importing a revised model with the same node names keeps
   bindings intact.
3. **Kinematics before dynamics.** Joint angles are functions of motor
   commands. Add inertia/gravity/collision only per-joint, only when a
   specific project needs it (balancing robot pitch is the first case).
4. **Same visuals, same language.** Bind mode reuses the designer's visual
   vocabulary (accent selection, pill toolbars, grid snapping, the
   "inside the canvas" anchoring rules). If it looks like a different product,
   it's wrong.
5. **Deterministic by default.** Given the same firmware and stimulus, the
   mechanism reproduces the same motion. Kinematic integration uses fixed
   timesteps with an accumulator — no frame-rate-dependent behaviour.
6. **Graceful degradation.** No model? Built-in primitives. Weak GPU? Reduced
   pixel ratio, no shadows. Fused single-mesh model? Still bindable as one
   rigid body with a pivot — limited, but never an error.
7. **Exportable.** Bindings live in the project JSON (see §8) so a shared
   project — including the five robot exports — carries its 3D twin with it
   and re-opens exactly as built.

## 4. Terminology

| Term | Meaning |
|---|---|
| **Model** | An imported glTF/GLB asset (or a built-in primitive assembly) shown in the 3D viewport. |
| **Node** | A named object in the model's scene graph (a mesh, a group, a bone). Joints and anchors attach to nodes. |
| **Part** | A node (or subtree) the user intends to move independently — a wheel, a leg, an arm link. Implicitly the subtree rooted at its joint. |
| **Joint** | A binding record: node + joint type + axis + limits + the circuit component that drives/receives it. |
| **Binding** | One joint's complete wiring between 3D and circuit (electrical pins → joint command; optionally joint state → sensor pins). |
| **Anchor** | A named point on the model with no motion of its own — e.g. the IMU mounting point, an ultrasonic sensor face, a line-sensor row. Anchors carry sensor geometry. |
| **Mechanical twin** | The runtime system: scene graph + joints + per-tick updates coupling pin/power values to poses and back to sensor values. |
| **Drive mapping** | The per-binding conversion from electrical quantities (PWM duty, signal angle, step pulses, voltage) to joint command (angle, angular velocity, position). |
| **Jog** | Manual test-drive of a joint from the binding panel without running the simulation. |
| **Pose** | Full set of joint angles + body transform at a tick — the twin's output state. |

## 5. The problem this solves

Concrete gaps today, using the catalogue robots as the motivating examples:

- **Project 21 (obstacle-avoiding robot):** the HC-SR04 model returns whatever
  distance the user/test scripts inject. The robot "drives" nowhere; steering
  is verified only by reading motor pins. With a twin, distance comes from a
  raycast against scene obstacles and the chassis actually turns.
- **Project 22 (line follower):** IR sensors return scripted states. With a
  twin, the sensor row samples a track texture under the robot's actual pose.
- **Project 24 (parking system):** works well even in 2D (servo + LCD), but a
  twin with a barrier arm and a little car makes it legible to beginners.
- **Project 26 (flex-sensor hand):** fingers are servo horns in 2D. With a
  twin, each finger is a small chain of joints curling in 3D — immediately
  understandable.
- **Project 30 (self-balancing):** impossible to demonstrate honestly in 2D —
  there is no tilt. With a twin, tilt is a real integrated state, the IMU
  reports it, PID output moves the wheels, and the loop closes. This is the
  flagship demo of the whole feature.

Beyond the catalogue: any user project with a moving part (the majority of
mechatronics class projects) hits the same wall — the circuit runs, the
*thing* doesn't move.

---

## 6. User experience: end-to-end flows

### 6.1 The leg-and-servo flow (the motivating example)

1. User has a schematic: Uno → servo driver pins → **Servo1** wired to D9.
2. User toggles the **3D view** and imports `robot.glb`. The model appears
   standing on the floor grid. The 2D canvas remains one click away.
3. User clicks **Bind mode** (toolbar in the 3D viewport, same pill style as
   canvas tools). The cursor becomes a picker.
4. User clicks the robot's left leg mesh. It highlights. The binding panel
   opens: *Joint type* (defaults to Revolute — a leg is a hinge), the axis
   gizmo appears at the hip with draggable rotation handles, limit fields
   (−90°…+90° prefilled).
5. User opens the component dropdown — it lists only components in the
   schematic — and picks **Servo1**. Pin mapping auto-fills from the wires
   (signal = the pin wired to D9). Gear ratio and invert available.
6. **Jog:** user drags the jog slider; the leg swings. Gizmo and slider agree.
7. Done. Press Run: the sketch's `servo.write(angle)` calls rotate the leg
   in 3D, in sync with the 2D servo horn.

Total added effort over today's workflow: import + ~6 clicks + one slider.
No Blender, no file editing, no re-export.

### 6.2 The rover flow (wheels + sensors from pose)

A student imports a rover model with named `wheel_left`/`wheel_right` nodes,
binds both to the L298N outputs, binds the HC-SR04 to a front anchor, places
three obstacle boxes on the floor, and runs project 21's sketch. The rover
drives forward (kinematic planar motion from motor powers), the ultrasonic
reading is the raycast distance to the box, the avoidance logic turns it
around the obstacle — visually, in 3D, driven by unmodified firmware.

### 6.3 The robotic-arm flow (chains)

Shoulder, elbow and wrist are three revolute bindings whose nodes form a
hierarchy in the model (or are made into one via attach-as-child in Bind
mode). Each binds to its servo. FK composes the chain: moving the shoulder
carries elbow and wrist with it, exactly like the real servo stack. End
effector pose can be read back as telemetry for verification.

### 6.4 The non-robot flow (anything with a schematic)

A student models a drawbridge in any free CAD tool, exports GLB where the
deck is one node and the counterweight another, wires a servo + limit switch
in the schematic, binds deck→servo (hinge at the pier) and limit-switch→deck
angle (sensor binding). Run: servo raises the deck, the limit switch asserts
at full open, the sketch's indicator LED responds. The identical machinery
serves fans (continuous joint), garage doors (prismatic), pan-tilt cameras
(two revolute joints), conveyor rollers (continuous), pump jacks (crank =
continuous + connecting-rod approximated as a second revolute), valves
(rotary with hard stops).

### 6.5 Flow when the model is "wrong"

- **Single fused mesh:** Bind mode still works — clicking any mesh lets the
  user place a joint pivot anywhere (gizmo origin draggable, axis
  orientable) and the *whole mesh subtree below the pivot in the scene graph*
  moves. For a fused car this means binding the whole car body as one rigid
  part with wheel-speed planar motion instead of spinning wheels — degraded
  but functional. The UI says so plainly ("one-piece model: wheels won't
  spin separately — split the wheels into separate named objects in your
  modeller for full articulation"), with a link to a 2-minute guide.
- **Wrong scale/origin:** import normalizes (ground-plane snap, centroid
  re-origin options); a scale field and manual offset nudges live in the
  model panel.
- **Missing names:** every node is still clickable by picking; names are an
  accelerator (auto-suggest bindings), never a requirement.

---

## 7. The binding model

### 7.1 Entities

- **ModelInstance** — one imported (or built-in) model placed in the 3D
  viewport. A project can have several (e.g. robot + obstacle props, though
  props need no bindings). Each has a transform (position/rotation on the
  floor) and a source (file reference or built-in id).
- **JointBinding** — attaches one scene node to one circuit component
  instance. Carries: joint type, axis, limits, drive mapping (which pins,
  what conversion), gear ratio, invert flag, and optionally a sensor
  reverse-mapping.
- **SensorBinding** — attaches a circuit sensor component to a model anchor
  or joint state: IMU→body pose, ultrasonic→anchor raycast, flex→joint
  angle, line array→track sampling under an anchor row, limit switch→joint
  angle threshold, encoder→wheel rotations.
- **Anchor** — a point (+orientation) on the model used for sensing or
  attachment, independent of joints. Anchors can be attached under any node,
  so they follow joints automatically (an IMU on the balancing robot's body
  follows pitch because it is parented to the body node).

### 7.2 Invariants

- Bindings reference circuit components **by instance id** (the same unique
  ids allocation already guarantees) — renaming/replacing a component in the
  schematic re-points or invalidates its bindings with a visible warning,
  never silently.
- Bindings reference model nodes **by name where available, else by scene
  path** (`root/chassis/leg_left`). Re-importing a model keeps bindings if
  names match; renames surface as broken bindings the user can re-point.
- One joint per node. One node can serve multiple sensor anchors.
- A component instance can drive multiple joints (e.g. one dual-motor driver
  chip → two wheel joints) via per-pin drive mappings; a joint is driven by
  exactly one electrical source (its mapped pins).

### 7.3 Binding lifecycle

`created (Bind mode) → validated (component exists? pins wired? node found?)
→ active (simulation running) → broken (component deleted / node renamed /
value out of range)`. Broken bindings render in-place in the 3D view (red
ghost + badge) and in a Bindings list panel with one-click repair (re-pick
component or node). Simulation still runs; the affected joint holds its last
pose and is visibly flagged — never a silent freeze.

---

## 8. Binding data schema

Bindings persist inside the project export (extending the existing
simulation-JSON schema with an optional `mechanicalTwin` block — absent =
2D-only project, fully backward compatible):

```jsonc
{
  "schemaVersion": 1,
  "board": "uno",
  "name": "Obstacle-Avoiding Robot",
  "components": [ /* existing circuit components */ ],
  "connections": [ /* existing wires */ ],
  "projectFiles": [ /* existing files incl. custom-component folders */ ],
  "mechanicalTwin": {
    "version": 1,
    "models": [
      {
        "id": "model-rover",
        "name": "Rover",
        "source": { "kind": "file", "fileName": "rover.glb", "uri": "project/3d/rover.glb" },
        "transform": { "position": [0, 0, 0], "yawDeg": 0, "scale": 1 },
        "anchors": [
          { "id": "imu", "node": "chassis/body", "offset": [0, 0.12, 0], "rotationDeg": [0, 0, 0] },
          { "id": "us_front", "node": "chassis", "offset": [0, 0.08, -0.14], "direction": [0, 0, -1] }
        ],
        "bindings": [
          {
            "id": "bind-wheel-l",
            "node": "wheel_left",
            "componentId": "l298n1",
            "joint": { "type": "continuous", "axis": [1, 0, 0], "gearRatio": 1, "invert": false },
            "drive": { "powerPin": "OUT1", "pwmPin": "ENA", "minPower": -1, "maxPower": 1 }
          },
          {
            "id": "bind-imu",
            "node": "chassis/body",
            "componentId": "mpu1",
            "sensor": { "kind": "imu", "anchor": "imu" }
          }
        ]
      }
    ]
  }
}
```

Notes:

- Model binaries are stored as project files (`project/3d/*.glb`) so the
  existing export/import carries them; size caps in §24 apply.
- Built-in models use `"kind": "builtin", "id": "rover-2wd" | "balancer" |
  "arm-3dof" | "fan" | …` and ship hard-coded node names — bindings to them
  are stable by construction.
- Schema versioning: `mechanicalTwin.version` gates migrations, following the
  same pattern as the top-level `schemaVersion`.

---

## 9. Joint types and parameters

| Type | Motion | Driven by | Typical uses |
|---|---|---|---|
| `revolute` | Rotation about an axis, limited angle range | Servo angle, stepper steps, motor position control | Legs, arms, flaps, hinges, steering |
| `continuous` | Unlimited rotation, speed-controlled | DC motor power/PWM, driver IN/ENA | Wheels, fans, rollers, rotors |
| `prismatic` | Translation along an axis, limited distance | Lead-screw motor, linear actuator, solenoid | Garage doors, drawers, linear stages |
| `fixed` | No motion (welded) — exists so a node can be an anchor parent or sensor mount without a joint | — | Sensor mounts, IMU placement |

Per-joint parameters (all shown in the binding panel, all jog-testable):
axis (unit vector, set by gizmo), pivot offset (gizmo position within the
node), `gearRatio` (motor rotations per joint rotation), `invert`,
`min`/`max` limits (angle or distance; continuous joints use speed limits
instead), and per-type drive scaling (§10). Optional Phase-3 parameters:
`inertia`, `damping`, `gravityTorque` (§12).

---

## 10. Electrical-to-mechanical interface

The twin consumes exactly what the circuit simulation already computes:
per-pin voltages/duties and component telemetry. Per component class:

- **Servo (signal pin):** pulse width → shaft angle via the servo model's
  own mapping (the same one the 2D horn uses today). Joint command = that
  angle × gearRatio, clamped to joint limits. This is the leg/arm/flap case
  and needs zero new electrical modelling.
- **DC motor driver (IN/ENA-type pins, e.g. L298N/TB6612 outputs):** two
  output channels; each channel's signed power = f(IN pins, PWM duty,
  direction pins) read from the driver component's output pins. Continuous
  joint angular velocity = power × maxJointSpeed × gearRatio.
- **Stepper (STEP/DIR):** signed step pulses accumulate into angle
  (steps-per-rev from the component/stepper settings); limit switches on the
  joint can feed back if bound.
- **Solenoid / relay-driven actuator:** pin high → prismatic joint to its
  extended end (with optional slew rate), low → retracted.
- **Generic pin-power fallback:** any component pin whose voltage the user
  maps manually: normalized power = clamp((V − Vmin)/(Vmax − Vmin)) →
  joint command. This covers custom/MCP-created actuator components and
  guarantees the system degrades gracefully for exotic parts.

Sensor-side interface (reverse direction) is specified in §13.

**Drive-mapping validation:** the binding panel checks that mapped pins
exist on the component and are actually wired (warn, don't block — an
unwired pin reads 0V, which is a legitimate configuration during bench
testing of the circuit alone).

---

## 11. Kinematics: how parts actually move

The model is a scene graph (Three.js `Object3D` tree). A joint attaches to a
node; motion is applied by setting that node's local transform from the
joint state, and the hierarchy does the rest — a shoulder joint's child
(elbow) follows automatically, exactly like servo horns stacked on a real arm.

Per tick:

1. Read drive inputs for every active binding (§10) → joint commands.
2. Integrate/step each joint state (angle or position), applying limits,
   gear ratio, invert.
3. Write transforms into the scene graph (pivot + axis rotation; for
   prismatic, pivot + axis translation).
4. Update anchors (world matrices) for sensor bindings (§13).
5. Render.

Pivots: the joint origin defaults to the node's own origin; the gizmo can
offset it (handles models whose leg geometry is offset from its hip point).
Axis is a unit vector in the node's parent space, aligned visually by the
gizmo's rotation handles. All math is standard transforms — this is the
boring, reliable 90% of the feature.

Attached (non-joint) subtrees — IMU module glued to a body, a camera on a
pan head — are just scene-graph children; they follow their parent joint for
free, which is why "mount the IMU on the body node" is the entire
configuration step for the balancing robot.

---

## 12. Dynamics: when kinematics is not enough

Kinematics answers "motor commanded angle X → place the part at X". Three
situations need actual dynamics (state integrates forces, not commands):

### 12.1 The balancing robot (1-DOF inverted pendulum)

State: pitch θ, pitch rate θ̇, wheel angle/speed φ, φ̇. Motor power from the
driver pins produces wheel angular acceleration; pendulum reaction torque on
the body is the classic cart-pole coupling. Semi-implicit Euler at 240 Hz
substeps (4 per physics tick at 60 Hz) is stable and indistinguishable in
practice. The IMU binding then reads θ/θ̇ from the twin instead of from a
scripted stimulus — closing the loop the catalogue project 30 needs. Gravity
torque is the whole point here, so this joint type carries `inertia` and
`gravity` parameters with sane defaults from the built-in model.

### 12.2 Planar driving (robots 21/22, toy cars)

Differential-drive or Ackermann kinematics on the ground plane: pose
(x, y, heading), wheel speeds from motor powers, no collisions. Obstacles
are optional boxes for raycasts; the robot does not collide with them in
Phase 1–2 (it drives through if the firmware misbehaves — acceptable, and
arguably instructive). Note: with steering servos, heading integrates from
front-wheel angle × speed (bicycle model), again a few lines.

### 12.3 Loaded joints (arms holding weight, springy hinges)

Phase 3 adds per-joint `inertia` + `damping` and an optional gravity torque
term computed from the subtree's approximate mass distribution (bounding-box
based, deliberately crude). A servo then sags under load exactly like the
real one — nice for teaching, unnecessary for most projects, hence late.

### 12.4 When to bring in Rapier

Full rigid-body simulation (collisions, stacking, tumbling) via Rapier WASM
is deferred until a concrete project needs bodies interacting beyond raycasts
and plane constraints. It is a ~1–2 MB WASM payload and a rigid-body
abstraction layer we would own above it; adopting it before a use-case exists
buys integration risk for zero user-visible benefit in the roadmap's first
three phases.

---

## 13. Sensor reverse-bindings (pose → signals)

Sensors stop being stimulus puppets and start reading the twin:

| Sensor | Binding kind | Twin computes | Feeds component model as |
|---|---|---|---|
| MPU6050 / any IMU | `imu` anchor | Body pitch/roll/yaw, angular rates, linear accel (finite-differenced) | Register values / telemetry the firmware reads |
| HC-SR04 ultrasonic | `rangefinder` anchor + direction | Raycast distance to nearest scene surface (cap at sensor max) | Echo pulse width / distance value |
| Line-sensor array | `line-row` anchor (N offsets) | Track texture/colour sampled under each sensor point | Digital/analog sensor outputs |
| Flex sensor | `joint-angle` | The bound joint's angle (or a mapped 0–100% bend) | Resistance/voltage via component's divider model |
| Rotary encoder | `joint-angle` on a continuous joint | Accumulated revolutions × counts/rev | Quadrature/pulse outputs |
| Limit switch | `joint-angle` threshold | Boolean from angle crossing min/max | Digital output |
| Servo feedback | `joint-angle` on the driven joint | Actual achieved angle (post-limit/sag) | Telemetry/readback where the model exposes it |

Design rule: sensor bindings write into the *same* stimulus/telemetry APIs
the component models already accept (attrs/interact/register writes), so the
sensor component's own logic — filtering, noise, protocol framing — remains
in code we already tested. The twin replaces the human/script poking the
sensor with ground truth from the pose.

---

## 14. Import pipeline for 3D models

1. **Formats:** glTF Binary (`.glb`) primary; `.gltf` + external resources
   accepted via folder import. Draco/meshopt-compressed assets supported
   (decoders are standard Three.js add-ons). No FBX/OBJ in v1 (convert paths
   documented; OBJ lacks node hierarchy guarantees we rely on).
2. **Validation (hard caps, §24):** file size, node/mesh/triangle counts,
   texture resolution. Oversized assets are rejected with a clear message,
   never silently truncated.
3. **Normalization:** ground snap (lowest point → y=0), unit scale options
   (mm/cm/m auto-detect by bounding box heuristic + manual scale field),
   re-origin choices (keep origin / centroid / ground-center). Applied as a
   wrapper transform so the source file is untouched.
4. **Node naming conventions (accelerator, not requirement):** recognize
   `wheel_*`, `hinge_*`, `joint_*`, `servo_*`, `fan`, `rotor`, `leg_*`,
   `arm_*`, `door`, `lid`, `flap`… and pre-suggest bindings. Unnamed models
   bind by clicking, per §6.5.
5. **Built-in primitives:** a small library ships in-app (balancing robot,
   2WD rover, 3-DOF arm, desk fan, drawbridge) assembled from Three.js
   geometry with correct node names — zero-friction onboarding and the
   reference models for tests.
6. **Fused-mesh reality:** many downloadable models are single meshes with
   baked wheels. Bind mode handles this honestly (§6.5): the whole mesh can
   still be a rigid body on the plane (drives around, wheels don't spin), or
   the user can set a joint pivot on it (e.g. whole model as a door on a
   hinge). Documentation includes a 2-minute "split your wheels in Blender"
   recipe for full articulation.

---

## 15. UI/UX design

### 15.1 Where the 3D view lives

A toggle in the simulator toolbar (next to Schematic View) switches the
canvas area between **Schematic (2D)** and **3D Twin**, or splits them
(side-by-side on wide screens). The automaton is the same project: same
components, same wires, same firmware — only the renderer changes. Splitting
is the default on desktop widths ≥1280px because watching your circuit *and*
its effect together is the entire point.

### 15.2 Bind mode

- Toolbar pill (same visual language as canvas tools): **Select · Bind
  Joint · Add Anchor · Done**, mirroring the Designer's Add-Pin/Bounds/Canvas
  pattern so the two editors feel like one product.
- Clicking a mesh in Bind mode opens the binding panel (right side of the 3D
  viewport, collapsible): node name, joint type segmented control, axis
  gizmo in-scene, limits/gear/invert fields, component dropdown (schematic
  instances only), pin mapping rows (auto-filled from wires), **Jog** slider
  + nudge buttons, validity messages inline ("Servo1 not found — component
  was deleted", "Signal pin D9 not wired").
- A **Bindings list** (like a layers panel) shows every joint/sensor binding
  with state: active, broken (red icon, one-click repair), or idle (model
  not imported).

### 15.3 Run behaviour

- Pressing Run starts circuit + twin together; Pause freezes both; speed
  multiplier applies to both (physics substeps scale accordingly, §16).
- Broken bindings never block a run: affected part holds pose, badge shows,
  Console gets one info line per broken binding.
- Camera: orbit/pan/zoom, plus preset views (Front/Side/Top/Chase — chase
  follows the robot in rover/balancer projects). Camera presets are view
  state, never saved into bindings.

### 15.4 Accessibility & input

Mouse-first design, but every binding action is reachable by keyboard
(tab through nodes list = Bindings list; arrows jog). Touch: tap-to-bind,
two-finger orbit; gizmo handles are ≥28px targets. Reduced-motion setting
disables camera transitions (never the simulation itself).

---

## 16. Runtime coupling with the simulator

Three clocks must agree: firmware/component simulation (existing tick
infrastructure), kinematics/dynamics, and rendering. Rules:

- **Render** via `requestAnimationFrame`. **Kinematics/dynamics** run on a
  fixed-step accumulator (configurable 60/120/240 Hz by phase; balancing
  dynamics 240 Hz) independent of frame rate — deterministic given the same
  input sequence, which is what makes golden-trajectory tests (§21) possible.
- **Electrical inputs** to joints are sampled once per physics tick from the
  latest component pin/power telemetry (the same values the 2D canvas
  renders). No new electrical modelling inside the twin.
- **Sensor outputs** are written back through the sensor components'
  existing stimulus paths **before** the next firmware-relevant tick, so
  firmware causally responds within one physics step.
- **Speed multiplier** (0.25×–4×) scales the accumulator budget, not the
  step size — behaviour identical, just more/fewer steps per frame; at high
  multipliers steps are batched and rendering may skip frames rather than
  spiral.
- **Reset** (Run restart) zeroes joint states, body pose and accumulators
  atomically with the circuit reset — no half-reset states where the robot
  is upright but firmware thinks it fell.
- **Determinism caveat:** browser timer jitter means input sampling at
  wall-clock boundaries can vary run-to-run by a tick; golden tests therefore
  assert ranges/properties (sign, settling, bounds) rather than exact floats,
  except for pure-kinematic servo-angle cases at rest.

---

## 17. Integration with the current codebase

Deliberately small surface area; everything electrical stays where it is.

| Touch point | Change |
|---|---|
| Project export/import (`downloadSimulationJson` schema) | Optional `mechanicalTwin` block (§8); old files without it load as 2D projects. Model binaries ride along as `project/3d/*` projectFiles (subject to §24 caps). |
| Component manifests | Optional mechanical metadata per component type: `actuator: { kind: 'servo'\|'dc-motor'\|'stepper'\|'solenoid', pins: {...} }` so the binding panel knows drive semantics; absent = generic pin-power mapping (§10). |
| SimulatorPage / CanvasSceneLayer | New 3D viewport component (Three.js) mounted beside the 2D canvas; runtime bridge subscribes to pin/telemetry state (existing telemetry + OOP snapshot plumbing) and writes sensor stimulus through the same paths the e2e harness/agent already use. |
| Component Designer (creator) | Custom components can *declare* themselves actuators/sensors via manifest (§10/§13) — MCP-created parts (flex sensor, motor driver) participate in bindings identically to catalog parts. |
| AI Agent / MCP tools (future) | Natural tool additions: `agent.bindJoint`, `agent.listBindings`, `agent.jogJoint`, `agent.setModel` — mirroring existing tool shapes; the screenshot-verify loop agents already use extends to the 3D view unchanged. |
| Undo/history | Binding edits are project-state edits → they ride the existing undo snapshot mechanism, not a side channel. |

Explicit non-change: the 2D schematic renderer, wire routing, and component
logic classes are untouched. The twin is a consumer/producer around them.

---

## 18. Worked examples

### 18.1 Self-balancing robot (the flagship closed loop)

```
            ┌──────────────── sketch (Uno) ────────────────┐
            │  read IMU angle ─► PID ─► motor driver pins  │
            └──────▲───────────────────────────┬───────────┘
      pose→IMU   │                        power│
            ┌────┴───────────────────────────▼───────────┐
            │  twin: pendulum dynamics (θ, θ̇, wheel φ)   │
            │  body pitch ← θ · wheels rotate by φ        │
            └─────────────────────────────────────────────┘
```

- Bindings: `wheel_left`/`wheel_right` → driver channels (continuous);
  IMU sensor binding on anchor `imu` parented to body node.
- Per physics tick: driver pin power → wheel torque → φ̈; pendulum coupling
  → θ̈ (gravity term sin θ); integrate. IMU model receives θ/θ̇-derived
  accel/gyro. The sketch's PID closes the loop through real pin values.
- Acceptance demo: nudge the body (click-drag in 3D, or a "disturb" button)
  — robot wobbles, drives, and recovers; push too far and it falls (θ beyond
  ~35° → falls flat, firmware keeps trying, user resets). This single demo
  sells the entire feature.

### 18.2 Robotic arm FK (three servos)

Shoulder (revolute, horizontal axis) → elbow (revolute, child of shoulder
node) → wrist. Servo angles θ1=30°, θ2=−45°, θ3=90° compose by hierarchy:
end-effector world transform = T_base · Rz(θ1) · T_link1 · Rz(θ2) · T_link2 ·
Rz(θ3) · T_tool. Nothing to solve — parentage does the work. Telemetry
exposes joint angles + end-effector position (computed from world matrices)
for sketch-side verification.

### 18.3 Drawbridge (non-robot, one servo + one sensor)

Deck node bound revolute at the pier to Servo1 (0–65° limits), limit switch
bound sensor-side to deck angle ≥64°. Sketch: button press → servo.write(65)
→ deck rises in 3D → limit asserts → sketch stops servo, lights "OPEN" LED.
Proves the pattern has nothing robot-specific in it.

### 18.4 Desk fan (continuous joint + generic pin mapping)

BLDC/esc-style component or a plain DC motor driven by a transistor pin →
continuous joint, speed = normalized pin voltage × maxSpeed. Add a
"speeds" knob component in the schematic and the fan visibly spools up/down
with inertia smoothing (Phase-1 kinematic ramp: first-order lag on speed —
two lines, feels mechanical immediately).

### 18.5 Line follower pose-sampling (robot 22)

Track = ground plane with a drawn line (texture or geometry strip). Sensor
row anchor samples the texture at each IR sensor's offset point each tick →
digital outputs into the IR components → sketch steering → planar pose
integrates differential wheel speeds → next tick's samples come from the new
pose. The loop is entirely pose↔sensor; no scripted stimulus anywhere.

---

## 19. Performance budget

Targets on a mid-range laptop (integrated GPU, 2020-era):

| Metric | Budget |
|---|---|
| Frame rate (1 model, ≤200k tris, ≤8 joints) | 60 fps |
| Draw calls (model + floor + gizmos) | < 150 |
| Physics/kinematics CPU (240 Hz pendulum + FK) | < 1 ms/tick |
| Imported GLB size cap (§24) | ≤ 25 MB per file, ≤ 12 MB recommended |
| Memory (scene + textures) | ≤ 512 MB |
| Rapier WASM (Phase 4, only if adopted) | ≤ 2 MB payload, lazy-loaded |

Degradation ladder (automatic, in order): disable shadows → pixelRatio 1 →
hide floor texture detail → primitives-only mode. The simulation itself
(kinematics) never degrades — only rendering does.

Mobile/touch: same budgets at 30 fps with shadows off; bind-mode gizmos get
larger targets (§15.4). A twin-less 2D project pays zero cost (the 3D module
is lazy-loaded with the viewport, exactly like other editor chunks).

---

## 20. Phased roadmap

**Phase 0 — spike (days).** Three.js viewport prototype in a branch: load one
built-in rover primitive, orbit camera, one servo-bound wheel rotating from a
sliding voltage jack. Exit criterion: a human watches a pin value move a 3D
part. Purpose: validate the bridge architecture before committing.

**Phase 1 — import + bind + kinematics (the MVP).** GLB import pipeline (§14),
Bind mode UI (§15), revolute/continuous/prismatic joints driven by servo /
DC-motor-driver / generic pin-power (§9–§11), bindings in export schema (§8),
built-in primitive models (rover, arm, fan, drawbridge). Exit criteria:
leg/servo, arm chain and fan demos work from schematic-only configuration;
round-trip export/import preserves bindings; `agent`-tool parity not required
yet. *This phase alone delivers the user's core ask.*

**Phase 2 — sensor reverse-bindings + planar driving.** IMU/encoder/flex/
limit-switch bindings (§13), differential-drive planar pose for rovers,
raycast ultrasonic, track sampling for line followers. Exit criteria: project
21 and 22 run closed-loop (sensors from pose, motors from firmware) on
built-in and one user-imported model each.

**Phase 3 — balancing dynamics.** Pendulum integrator (§12.1), IMU-from-pose,
disturb interaction, fall detection. Exit criterion: project 30 sketch
balances the built-in model from a nudge, repeatedly.

**Phase 4 — optional depth.** Per-joint inertia/gravity sag (§12.3),
Rapier-backed collisions/free bodies (§12.4), MCP tool surface
(`agent.bindJoint/jogJoint/setModel`), model library sharing. Each item
independently adoptable; none blocks earlier phases.

Order rationale: every phase is demoable standalone and de-risks the next.
If time stops after Phase 1, users still have the feature they asked for.

---

## 21. Testing strategy

- **Golden trajectories (headless):** scripted firmware + stimulus sequences
  with asserted pose ranges at timestamps (servo sweep reaches 65°±1°, rover
  heading changes sign after obstacle approach, balancer recovers from 10°
  nudge within 2 s). Ranges, not exact floats (§16 determinism caveat),
  except at-rest kinematic poses which are exact.
- **Binding round-trip:** build bindings → export → import in a fresh
  context → bindings intact, node names resolve, broken-binding path
  exercised by renaming a node in a copy of the GLB (via a test fixture with
  a pre-renamed node) and asserting repair UX data (not pixels).
- **Determinism:** same scenario twice → joint trajectories within tolerance;
  fixed-step accumulator verified by running at artificially throttled
  frame rates (headless rAF at 15fps) and asserting equal end poses.
- **Performance regression:** reference model (200k tris) frame-time budget
  in CI (headless Chromium software-GL numbers are indicative only — treat
  as smoke, not gate).
- **Screenshot iteration:** visual features get the screenshot→critique→fix
  loop used for the panel work, at desktop + narrow widths, for Bind mode
  and each built-in model. A binding gizmo misaligned by 20px is a failing
  test a human catches and a unit test won't.

---

## 22. Alternatives considered

| Option | What it gives | Why not sufficient alone |
|---|---|---|
| **Webots** | Gold-standard robot physics, URDF import, motors/IMU closed loop | Heavy native app; web presence is streamed pixels from a server. Embedding means adopting their runtime wholesale — incompatible with our in-browser circuit sim. |
| **Gazebo (Sim)** | ROS-grade robot simulation, SDF models | Desktop/Linux-first; no browser circuit editor story. |
| **NVIDIA Isaac Sim** | Photoreal physics at scale | GPU server + streaming required; absurd overkill/cost for a classroom editor. |
| **MuJoCo (+ WASM bindings)** | Superb contact physics, browser demos exist | Physics engine only — no editor, no circuit coupling; we'd still build everything in §7–§17 above it. Candidate inside Phase 4, not a platform choice. |
| **CoppeliaSim** | Friendly GUI robot scenes | Native app; similar embed mismatch as Webots. |
| **Unity/Unreal + streaming** | Gorgeous 3D, mature tooling | Runtime weight, build pipeline, and streaming latency; our editor is a web app — Three.js is already the right-sized renderer. |
| **Wokwi / Velxio / Tinkercad** | Excellent electronics simulation | 2D only; no coupled mechanical twin. They validate the circuit half of this design; the twin is the differentiator. |
| **Do nothing (2D animation only)** | Servo horns spin in the drawing | Fails the core request: users cannot see *their build* move, and projects 21/22/30 cannot be demonstrated honestly. |

Conclusion: build the twin natively (Three.js + custom kinematics first,
Rapier only if a use-case demands rigid bodies). It is the only option that
keeps one project file containing circuit + firmware + mechanics — which is
the product's whole premise.

---

## 23. Risks, limitations and open questions

1. **Model variance (highest risk).** User GLBs vary wildly in scale, origin,
   node naming and whether wheels are separate objects. Mitigations §6.5/§14,
   but expect a long tail of "my model doesn't articulate" support questions.
   The built-in primitives + the split-wheels guide are the pressure valve.
2. **Unity of effort vs. payoff.** Phase 1 is the payoff; Phases 2–3 are
   where schedules slip (sensor-from-pose edge cases, pendulum tuning).
   Roadmap is ordered so each phase ships value alone.
3. **Tick coupling subtleties.** Reading pin power at physics rate from a
   simulation whose components update on their own phases can alias PWM.
   Mitigation: sample *duty* (the component's own computed value), never raw
   waveform, for motor power.
4. **Determinism vs. liveliness.** Fixed-step honesty (§16) can feel stiff if
   steps are visible; render interpolation between physics states is the
   standard fix and is in Phase 1 scope for joint angles.
5. **Open questions for the owner:**
   - Ship built-in models under what licence/source? (Procedural primitives
     avoid the question entirely — recommended.)
   - Cap concurrent models at 1, or allow props (obstacles, tracks) as
     unbound models? (Props are cheap; recommend allow, cap total triangles.)
   - Should `agent.*` MCP tools gain binding operations in Phase 1 or wait
     for Phase 4? (Recommendation: Phase 4; UI-first.)
   - Editor layout: split-view default replacing 2D canvas, or toggle?
     (Recommendation: split ≥1280px, toggle below.)

---

## 24. Security and abuse limits

Imported models are untrusted content. Rules:

- Size caps: ≤25 MB per GLB, ≤50 MB per project 3D assets; node cap 5,000;
  triangle cap 2M (auto-reject with message, never partial-load).
- Parsing via Three.js GLTFLoader in a worker where feasible; Draco/meshopt
  decoders served from our own bundle (no third-party wasm URLs — CSP stays
  self-only). glTF has no code execution, but decoder CVEs are a real class —
  keep decoders updated, disallow external resource URLs in `.gltf` JSON
  (all resources must be embedded or in-project).
- No scripts, no `onLoad` callbacks from model metadata; node names are
  sanitized before use as identifiers (bindings reference them as data only).
- Exported projects with embedded models follow the same caps on import —
  import validates before instantiating anything.

---

## 25. Glossary

- **Actuator component** — a schematic component with mechanical output
  (servo, DC motor, stepper, solenoid, driver-stage). Declared via manifest
  metadata (§17).
- **Anchor** — a named mount point on a model for sensing/attachment (§7).
- **Binding** — the record wiring one joint/sensor relationship between a
  model node and a circuit component (§7–§8).
- **FK (forward kinematics)** — computing part poses from joint angles down
  the hierarchy (§11).
- **Gizmo** — the in-scene widget for positioning/rotating a joint pivot or
  axis in Bind mode (§15).
- **Jog** — manually driving a joint from the binding panel to verify it
  (§6.1).
- **Kinematic twin** — the Phase-1 motion model: commands → angles, no forces.
- **Mechanical twin** — the whole subsystem coupling circuit ↔ 3D (§16).
- **Pose** — complete joint/body state at a tick (§4).
- **Prismatic joint** — sliding joint along an axis (§9).
- **Revolute joint** — rotating joint about an axis (§9).
- **Reverse binding** — pose/joint state feeding a sensor component (§13).

---

## 26. Decision log

| # | Decision | Rationale (short) |
|---|---|---|
| D1 | Kinematic-first; dynamics per-joint when needed | Covers all catalogue projects; rigid-body engine only if a use-case demands it (§12.4) |
| D2 | Bindings reference component instance ids + model node names | Survives rewiring/re-import; renames degrade to repairable broken bindings (§7.2) |
| D3 | Three.js + custom FK, Rapier optional later | Right-sized renderer already in web ecosystem; avoids engine lock-in (§22) |
| D4 | Built-in primitive models ship with the feature | Zero-friction onboarding; stable node names for tests/demos (§14.5) |
| D5 | Bindings stored in export JSON `mechanicalTwin` block | One project file carries circuit + firmware + mechanics (§8) |
| D6 | Balancing robot gets a dedicated 1-DOF dynamics model | Cheapest honest closed loop; full rigid-body unnecessary (§12.1) |
| D7 | Sensor bindings reuse existing component stimulus APIs | No forked sensor models; tested code paths stay tested (§13) |
| D8 | MCP binding tools deferred to Phase 4 | UI-first validation of the whole concept before automating it (§23 Q3) |

*End of proposal. Pick up at Phase 0 (§20) when scheduled.*



