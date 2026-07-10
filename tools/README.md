# Gallery tools

This gallery is maintained from the LocalText2Voice app repository.

Useful commands from the workspace root:

```powershell
python course_to_podcast/tools/create_voice_gallery_seed.py
python course_to_podcast/tools/generate_voice_gallery_previews.py qwen --app-root course_to_podcast/dist/LocalText2Voice --force
python course_to_podcast/tools/validate_voice_gallery.py LocalText2Voice-VoiceGallery
```

Preview generation uses the app's local runtime managers, so the target TTS
engine must already be installed on the developer machine or in the portable
Windows app passed through `--app-root`.
