# Digital Human Workflow

This workflow is designed for Blender users who want to build a speaking or animated digital human from existing assets.

## 1. Start with a base character

Recommended sources:

- MPFB or MakeHuman for editable human bodies
- Ready Player Me for quick stylized avatars
- Blender Studio characters for learning production-quality rigs
- Sketchfab or BlenderKit for existing models after license review
- Hunyuan3D, Meshy, or Tripo for AI-generated rough concepts

## 2. Clean the model

- Check scale and orientation.
- Remove duplicate vertices.
- Fix flipped normals.
- Reduce excessive geometry if the model will run in real time.
- Separate body, eyes, teeth, hair, and clothes when needed.

## 3. Materials and textures

- Use PBR materials where possible.
- Keep texture names clear.
- Prefer `2K` textures for real-time prototypes unless close-up quality requires more.
- Use CC0 material libraries such as Poly Haven and ambientCG for clothing and environment materials.

## 4. Rigging

Common options:

- Mixamo for fast automatic body rigging
- Rigify for Blender-native control rigs
- Auto-Rig Pro or other paid tools for production-friendly rigs
- Manual rigging for final characters that need precise deformation

## 5. Facial animation

For a speaking assistant, plan these shape keys:

- Blink left and right
- Smile
- Brow up/down
- Jaw open
- Mouth close
- Mouth shapes: A, E, I, O, U, M

For higher quality, add cheek, eyelid, and tongue controls.

## 6. Motion and voice

For a simple app character, start with:

- Idle
- Thinking
- Speaking
- Listening
- Greeting

Speech can drive mouth shapes through audio amplitude, phoneme detection, or a dedicated lip-sync tool. Body animation can come from Mixamo, Rokoko, DeepMotion, or hand-keyed Blender actions.

## 7. Export

- Use `.blend` as the source format.
- Use `.glb` for web, Three.js, desktop embedding, and quick previews.
- Use `.fbx` for Unity, Unreal, Maya, and animation pipelines.

Always test the exported file in the target runtime before finalizing the asset.
