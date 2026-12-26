# Super Playa

[Mix in your browser](https://ordinarykids.github.io/super-playa/)

**Two songs** prepares a mashup from local audio. Pick both songs together, then press **Play**. The first supplies a vocal estimate and the second supplies drums. Use **Swap songs** to reverse them. Play can be queued during analysis.

- Change sections with the **Main** and **Alt** pads on either deck. The next beat triggers the change.
- Tap **Edit loop** on A, or the beat title and **Edit** on B. Adjust the start, bar count, label, sound and source BPM for the loop. A **Chorus** suggestion comes from repeated, energetic phrases. Verify it by ear.
- Drag the records to mix A and B. Adjust the shared tempo from 70 to 180 BPM. The bass ducking control reduces the low end of A and the bass layer when the kick hits.
- Choose **Beats** to add several backbeats. **New beat** cycles through them and the five built-in patterns.

## Playlist

Add up to ten local songs. **Match two** compares estimated parts and tempos and fills A and B. Use the buttons on each row to change assignments or layer bass and music from two more songs. Each extra layer has a volume slider. Tap its selected button again to remove it.

**Open list** reads a JSON file with a name and a tracks array. Each track needs a title, artist and numeric bpm. Match local files by title or use **Match file** on a specific row. The list supplies references only.

The browser uses local signal processing to estimate parts. Centered instruments can bleed into vocals, and instrumental tracks may have no voice. For cleaner separation, the native build uses a local neural model on compatible Apple devices.

## Local playback

Audio stays on the device for the session. Reloading clears the imports. Choose files under six minutes, up to 12 imported beats or 10 playlist songs. The player and demo audio are embedded in `index.html`. Save it for offline playback. GitHub Pages serves the root of `main`.
