# BrickTales — Python-only brick animation test

**No Blender, GPU, or paid assets required.** This is a starter project that generates an original vertical 3D short using procedural plastic bricks, Panda3D, and FFmpeg. No copyrighted character models are included.

## What the sample does

"The Lost Signal" is a ten-second story: an explorer finds a stranded robot in a brick desert, supplies a power cell, and celebrates when the robot wakes up. It has three authored camera shots, animated limb joints, a glowing signal, English captions, simple contact shadows and rounded plastic geometry. All parts are generated in Python.

This is a **silent** video test. There is no soundtrack or narration included.

## Option A: Render online using GitHub Actions

Your computer does not have to render the video. GitHub runners have usage limits; check your account's available Actions quota. This workflow is provided for a new, empty repository and the runner configuration is designed to use software rendering via Mesa/EGL.

1. Extract this ZIP to an ordinary folder. Open the extracted folder and find `render.py`, `requirements.txt`, `story.json`, `story_frost.json`, and the hidden `.github` folder.
2. On GitHub, create a new repository. You can choose Private if you do not want the source to be public.
3. Upload the five visible files (including this README) into the root of the repository. Do not upload the ZIP itself.
4. Make sure the workflow exists at exactly `.github/workflows/render.yml`. If you cannot upload the hidden folder, use GitHub **Add file → Create new file**, enter `.github/workflows/render.yml` as the name, copy the workflow contents from the extracted archive, and commit it. The root of the repository must look like:

       .github/workflows/render.yml
       render.py
       requirements.txt
       story.json
       story_frost.json
       README.md

5. Click the **Actions** tab. If prompted to enable Actions, read the prompt and enable it. Select **Render BrickTales short** in the sidebar, then **Run workflow**. Choose `preview` for 540 × 960 or `full-hd` for 1080 × 1920. Choose `desert` or `frost`. Click **Run workflow** again.
6. When the job completes, open the run and download the **BrickTales-Video** artifact. GitHub supplies a ZIP containing the resulting MP4. Unzip and play it.

No API keys, secrets, local Blender install, nor repository write permission for the workflow are required.

**Note:** the Python renderer was tested with headless software rendering in the development environment; this exact hosted GitHub workflow has not been run in your account. A runner policy or package change can prevent the job from starting.

## Option B: Run locally (optional)

Install Python 3.12, FFmpeg and compatible graphics drivers. FFmpeg must be available on PATH. From inside the project folder:

```bash
python -m pip install -r requirements.txt
python render.py --width 360 --height 640 --fps 12
```

The small preview is recommended for a low-end laptop. Wait for completion, then find the MP4 in `output/`. For Linux software rendering, prefix the render command with `LIBGL_ALWAYS_SOFTWARE=1`. On Windows, the script uses the native graphics pipe; a compatible driver is required. If the default renderer is not usable, prefer GitHub Actions. 

For high quality:

```bash
python render.py --width 1080 --height 1920 --fps 24 --output output/short.mp4
```

For the alternative frosty palette:

```bash
python render.py --story story_frost.json --width 540 --height 960 --fps 24 --output output/frost.mp4
```

## Customize

Open either JSON in a text editor. The hex values (e.g. `#147E86`) control the suit, trim, skin, robot shell, robot light, and terrain colors. Edit the three short caption strings to fit the story. Ensure each caption is concise. The random seed makes the small scenery details deterministic. The title and names are metadata, not additional text rendered on screen.

## Limits and next steps

- The two JSON files change the visual palette and captions. They use the same basic rescue choreography and character shapes.
- The Python file includes explorer and robot character builders, joint poses, reusable brick meshes, procedural terrain and camera shots; new shapes, environments and story actions can be added in Python.
- This is **not** yet a text-prompt-to-any-story generator. It's a reusable proof of concept. New plots, actions, characters, and props require authored animation logic.
- The fixed ten-second runtime is intentional for this first speed/quality test.
- Free hosted CPU rendering is subject to GitHub account quotas and runner availability. The video render speed varies by machine; preview and full HD use the same story.
