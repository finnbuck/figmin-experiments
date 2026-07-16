# Figmin Experiments

Experiments and plans for building spatial apps in Figmin XR (mixed-reality
platform for Meta Quest, Steam VR, Windows, Vision OS, iOS).

## Key files

- `SKILL.md` — comprehensive Figmin XR Scripting API reference (object
  creation, transforms, physics, sketches, input, multiplayer, MCP agent
  bridge). Consult this before writing any Figmin XR JavaScript.
- `spawning_objects_from_laptop.txt` — researched plan for letting a laptop
  outside the XR experience select 3D models that instantly appear in the
  headset scene. Covers the architecture (spatial app + controller page +
  Firebase RTDB via REST polling), hosting requirements, pitfalls, and the
  decided approach. Read this before working on the laptop-to-headset
  spawning project.
- `taking_snapshots.txt` — plan for a future add-on: headset user pushes a
  button, the MCP agent camera captures the virtual scene, and the picture
  shows up on the laptop via the same Firebase relay.
- `museum-plan.md` — plan for a museum experience.
- `facial-recognition.txt` — notes on facial recognition experiment.
