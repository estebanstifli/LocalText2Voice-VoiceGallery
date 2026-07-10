# LocalText2Voice Voice Gallery

External voice catalog for LocalText2Voice. The app can sync this catalog into a local SQLite cache, play fast preview audio, and download only the voices the user wants.

Current seed:

- Chatterbox reference voices with previews.
- OmniVoice reference and designed voices with previews.
- Kokoro built-in model speakers with generated previews where supported by the local backend.
- Qwen built-in speaker/language combinations with generated previews.
- Piper voices discovered from the LocalText2Voice development workspace with previews.

Current preview coverage: 144 of 145 catalog entries. The only missing preview
is `kokoro_zf_xiaobei`, because the current Kokoro/espeak backend does not
support language `zh`.

Validate before pushing:

```powershell
python course_to_podcast/tools/validate_voice_gallery.py LocalText2Voice-VoiceGallery
```
