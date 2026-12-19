# Sonora S–04

**Audio post-production workbench for spotting, sound search, and take editing.**  
Designed and developed by Diego Chávez.

![Sonora's expanded timeline and take editor with a synthetic session](media/take-editor.png)

Sonora takes a video from a spotting plan to an editable sound session. It connects a native Windows interface built in Rust to the Perceptual Translation System (PTS), which uses CLAP to search a local sound library by description.

## From spotting to sound edit

1. **Spot the video.** Create empty cues for ambience, Foley, effects, and sound design. Spotting can use local cut detection or visual analysis with Codex. Stereo ambience layers alternate between track groups so adjacent shots can overlap.
2. **Find sounds in your library.** Index a local library with PTS and retrieve up to three ranked candidates per cue. Sonora places the first result on the main lane and keeps the alternatives available for audition.
3. **Edit the take.** Audition candidates, swap the entire cue, or drag across a take to use just that passage. The expanded timeline supports trimming, splitting, and moving cues. Edits between takes get equal-power crossfades of up to 10 ms.
4. **Export the session.** Export a SoundCraft session with the video, cue sheet, consolidated cue audio, and a stereo reference mix. Alternate takes remain editable in the Sonora project.

## Interface

The interface draws on studio hardware. Physical-style transport buttons and rotary controls sit alongside digital displays for timecode, waveform, spectrum, and spectrogram. The screenshot shows a synthetic session built for this showcase.

## Availability

This is a portfolio showcase. The application, source code, and project files are proprietary and are not distributed here.

For commercial inquiries, contact Diego Chávez through his [GitHub profile](https://github.com/DIEGOGCHM).

© Diego Chávez. All rights reserved.
