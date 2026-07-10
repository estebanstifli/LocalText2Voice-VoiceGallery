# LocalText2Voice Voice Gallery

External voice catalog for LocalText2Voice. The app can sync this catalog into a local SQLite cache, play fast preview audio, and download only the voices the user wants.

Current seed:

- Chatterbox reference voices with previews.
- OmniVoice reference and designed voices with previews.
- Kokoro built-in model speakers, with a curated preview subset.
- Qwen built-in speaker/language combinations, with a curated preview subset.
- Piper voices discovered from the LocalText2Voice development workspace with previews.

Validate before pushing:

```powershell
python course_to_podcast/tools/validate_voice_gallery.py LocalText2Voice-VoiceGallery
```
