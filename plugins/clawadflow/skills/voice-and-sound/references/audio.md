# audio
Sound for a video: voice over music, a soundtrack on a clip, noise clean-up, cutting on the beat.

## Tools
- `analyze_audio`: loudness, silences, estimated tempo and beat times. Free.
- `clean_audio`: reduces steady noise and levels loudness. It does not split a voice from music.
- `mix_audio`: 2 to 6 tracks into one WAV, each with volume, start and fades.
- `generate_sound_effect`: an effect or a loop of up to 22 seconds. Describe the sound, not the scene: "glass bottle set on a wooden table, close".
- `generate_music`: a music bed or a song from a description. `separate_music_stems` splits a finished track.
- `add_audio_to_video`: puts a voice or music asset on a video, mixed with or replacing its sound.

## Voice over music
1. Get both files into the library (`generate_voice`, `get_upload_url` or `upload_asset`).
2. `analyze_audio` on each. Speech near -16 LUFS is a good target; music under speech sits 12 to 18 dB lower.
3. `mix_audio` with the voice at volume 1 and the music at about 0.15 to 0.25, fade_in and fade_out on the music.
4. `add_audio_to_video` with audio_mode replace to put the mix on the picture.

## Cutting on the beat
1. `analyze_audio` with fps set to the video frame rate. Check tempo_confidence; under 0.3 the tempo is a guess.
2. Use beats (seconds) as cut points in `stitch_clips`.

## Limits
Tempo is an estimate; half or double tempo is the usual error.
