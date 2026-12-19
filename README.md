# Sonora S–04

**Audio post-production workbench for spotting, sound search, and take editing.**  
Designed and developed by Diego Chávez.

![Sonora's expanded timeline and take editor with a synthetic session](media/take-editor.png)

Sonora takes a video from a spotting plan to an editable sound session. Its native Windows interface is built in Rust and uses PTS to find sounds for each cue.

## What is PTS?

The **Perceptual Translation System (PTS)** is a multimodal sound design system that runs locally. It translates images, video, and written direction into sound design suggestions, retrieves sound clips from a local library, and can synthesize new effects.

- **Image and video interpretation.** For still images, PTS uses CLIP to match the image against a visual vocabulary and turn those matches into sound descriptions. Written direction can guide the search alongside the image. For video, PTS analyzes windows of frames with a vision model to identify timed actions and changes in ambience, then turns those observations into sound queries.
- **Library retrieval.** CLAP represents sound descriptions and audio segments in a shared space. PTS searches a FAISS index and returns ranked clips with a source file and a time range. A description such as “a heavy wooden door slowly opening” can therefore match a passage within a longer recording.
- **Sound synthesis.** PTS can generate new sound effects locally from text prompts using Stable Audio Open.

Sonora uses PTS's library retrieval. In Sonora, local cut detection or Codex handles the spotting, then PTS searches the library for each cue. Sonora brings the ranked passages into the timeline as editable takes.

[Read the PTS documentation](https://perceptual-translation-system-docs.vercel.app/)

## From spotting to sound edit

1. **Spot the video.** Create empty cues for ambience, Foley, effects, and sound design. Spotting can use local cut detection or visual analysis with Codex. Stereo ambience layers alternate between track groups so adjacent shots can overlap.
2. **Find sounds in your library.** Index a local library with PTS and retrieve up to three ranked candidates per cue. Sonora places the first result on the main lane and keeps the alternatives available for audition.
3. **Edit the take.** Audition candidates, swap the entire cue, or drag across a take to use just that passage. The expanded timeline supports trimming, splitting, and moving cues. Edits between takes get equal-power crossfades of up to 10 ms.
4. **Export the session.** Export a SoundCraft session with the video, cue sheet, consolidated cue audio, and a stereo reference mix. Alternate takes remain editable in the Sonora project.

## Workflow demo

[![Play the 23-second Sonora workflow demo](media/workflow-preview.jpg)](https://diegogchm.github.io/sonora-showcase/)

The demo follows one cue from local spotting and PTS search through auditioning, swapping a take, and combining passages from Top 1, Top 2, and Top 3. The scene and sound library were created for this demonstration.

## Interface

The interface draws on studio hardware. Physical-style transport buttons and rotary controls sit alongside digital displays for timecode, waveform, spectrum, and spectrogram. The screenshot shows a synthetic session built for this showcase.

## Availability

This is a portfolio showcase. The application, source code, and project files are proprietary and are not distributed here.

For commercial inquiries, contact Diego Chávez through his [GitHub profile](https://github.com/DIEGOGCHM).

© Diego Chávez. All rights reserved.
