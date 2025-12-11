```markdown
# Low-poly Subaru "Impreza" for Trigger Rally — Easy Install

This bundle contains:
- create_impreza_blender.py — Blender script to generate `impreza.glb`.
- impreza_car.ini — Trigger Rally car config template.
- README.md — this file.
- install.sh / install.ps1 — simple installers that copy files into your Trigger Rally installation.
- GitHub Actions workflow that builds the GLB and uploads a ZIP artifact with the car files.

Quick options (pick one)

1) One-line install (Linux/macOS)
- If you already have `impreza.glb` in the repo root:
  TRIGGER_RALLY_DIR="/path/to/trigger-rally" ./install.sh --target /path/to/trigger-rally
- If you have Blender installed locally and want the script to build the GLB:
  TRIGGER_RALLY_DIR="/path/to/trigger-rally" ./install.sh --target /path/to/trigger-rally

2) One-line install (Windows PowerShell)
- Open PowerShell as admin (if needed), then run:
  .\install.ps1 -Target "C:\path\to\trigger-rally"

3) Use GitHub Actions artifact (no Blender locally)
- If the repository has the provided workflow enabled and has run at least once, go to:
  Actions → build run → Artifacts
  Download the "impreza-car-zip" artifact. Unzip and copy the contained folder into:
  <trigger-rally-root>/data/cars/impreza

Notes
- The installers will create the destination directory if missing.
- If your Trigger Rally build expects a different car config format, open `impreza_car.ini` and adapt the keys to your game's format.
- To change paint color or proportions, edit `create_impreza_blender.py` and re-run Blender locally or via the workflow.

If you want, I can:
- Commit these installer files and updated workflow to your repo (give me owner/name, branch).
- Update the workflow to create a GitHub Release and attach the ZIP instead of (or in addition to) an artifact.
- Rename the car to remove trademark references.

```
