# Own-voice workflow

Changes to `SYSTEM_PROMPT.md` for videos narrated with a cloned voice. Everything here comes from one complete live run (December 2026): 11 scenes, 75 seconds, 1920x1080, Spanish. The app may change; check the screen before trusting a selector.

## Why the original flow was not enough

The generator makes picture and sound together. When you give it your own audio, it follows the lips well, but the clip's soundtrack comes back with invented sound mixed in and your voice at about a third of its volume. In our test the invented sound included speech in another language.

The lips stay aligned with the original audio (0 ms offset in all 11 scenes). So: generate with your audio, mute the clips, and put the clean audio back on its own track.

## Steps

### 1. Script

- Split it into a greeting (per client), a fixed body (reused) and a farewell (per client).
- Ask for the client's name and company before every run.
- Spell acronyms the way they should be pronounced.

### 2. Voice

- Import Media > CloneVoice.ai: category Cloned, then the language. Voices only appear once the right language is selected. Limit: 6000 characters.
- Generate long blocks, not one line at a time. The rhythm is more natural.
- **Clear the text box before each block.** Select-all plus typing inserted new text into the middle of the old text and produced scrambled audio. Set the value to empty by script, then type, then read the box.
- Check the character counter or the audio length before using the result.

### 3. Clean and cut the audio

This can be done inside the page with `OfflineAudioContext`, without downloading anything.

- Optional tone: +2.5 dB below 220 Hz, -3 dB around 3.4 kHz, -2.5 dB above 7 kHz, light compression, peak at 0.89.
- Find silences and cut only there. Each piece must be under 10 seconds, the limit for imported audio. Pieces of 4 to 9 seconds worked well, and need fewer cuts than the 100-character script limit.
- Name the pieces in order (`e01-...`, `e02-...`) and upload them to the media library.

### 4. Base image

- Use one base image for every scene. This kept the face, clothes and room the same in all clips.
- Open the library and confirm the image is really there. In our run Save Image was pressed and the folder was still empty.
- If it is missing, a frame from a finished clip can be captured to a canvas and uploaded as PNG.

### 5. Generate the scenes

Create Video From Prompt, then:

1. Pick the aspect ratio.
2. Tick **Narration Video (Choose my Audio)**. With your own audio this does move the lips.
3. Use from Library > base image.
4. Confirm that **Share this in the public gallery** is off.
5. Create Video > Import Audio > select > the scene's audio > Create Narration Video.

The settings stay in place, so the next scene only needs step 5. Keep at most 5 running. Each took roughly 1 to 3 minutes.

Video prompt used for every scene:

> Static locked camera, medium shot. The [person] looks directly at the camera and talks, lips precisely in sync with the provided voice audio, natural blinking, subtle head movement, calm warm friendly expression, small natural hand gestures. When the voice stops, he closes his mouth and smiles gently. Only his voice, no other voices, no background speech, no music.

The last sentence did not stop the app from adding sound. Mute the clips anyway.

Write down which audio went with which clip. Captions look the same when the prompt is the same, so use submission order and the time in the file name.

### 6. Review each clip

- Look at several frames: same face, mouth moving, mouth closed at the end.
- Check the last second. One clip faded to black after the voice ended and had to be trimmed.

### 7. Timeline

1. Zoom out, then drag the clips in order onto track 1. They snap to the previous clip.
2. Trim any bad ending by dragging the clip's right edge.
3. Auto Align Clips on track 1.
4. Mute track 1.
5. Read the exact start of each clip in milliseconds (`app.getProjectData().data[0].bricks`, field `left`).
6. Build **one** audio file that places each piece at its clip's start time. Upload it and drop it on track 2 at zero. Only one item has to be aligned, instead of one per scene.
7. Save. To remove a clip, right-click > Delete; the Delete key did nothing.

### 8. Export and check

- Export Video: High, FullHD, mp4.
- Compare the exported soundtrack with the clean audio. In our run they matched fully, about 3 dB quieter.
- Look at the frames just before and after each cut.
- The app showed a 50-day limit for hosted files, not 60. Keep your own copy.

## Click notes

- `Create Video` ignored scripted clicks. Scroll it into view and click by coordinates.
- Library items, folders and `Choose` accepted scripted clicks.
- Finished clips move to a CDN, so an address that worked during generation can return 404 later. Dragging the clip to the timeline shows the current address.

## For the next client

The fixed scenes and their audio can be reused while the app still hosts them, or from your own copies. Only the greeting and farewell need new audio and new clips; then rebuild the single audio track, because start times may change.

## Privacy and consent

- Use only a face and a voice you have permission to use.
- Keep photos, scripts and client names out of public repositories.
