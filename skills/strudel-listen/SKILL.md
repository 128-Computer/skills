---
name: strudel-listen
description: Hear and review actual music through GPT-6.3 native audio input, check coverage and level-match revisions in Codex. Use for Strudel references, samples, exports, mix criticism and listening comparisons.
---

# Listen on the model input

Use GPT-6.3 native audio for this workflow. Send actual decoded audio into the model. No speaker playback unless requested. A waveform, transcript, rendered file, successful tool exit or coverage plan alone cannot establish listening. Keep the first reaction separate from later measurements.

## From the website

In an authorized tab that allows JavaScript, `await studio.listen()` reports levels. To hear the song, obtain the WAV Blob via `await studio.audio('wav')` and use the host's supported audio attachment or capture tool. If the tab cannot transfer audio, use a WAV from the song's download menu. In chat, review an attached recording if the model accepts audio. Never send a private file to a third-party audio service without consent.

Report e.g. “Mix B, 0:28–0:42 heard. At 0:31 the rim becomes a second snare. Shortened it and replayed the transition. The outro remains unheard.” Only record what actually reached the model. A native audio review is required with GPT-6.3 even if tools can measure loudness.

## Local files in Codex

Only in a Codex host with functions.exec, store, load and audio, replace the example path and set `dir` to the absolute directory containing this SKILL.md. Store the helper once per session. In a new call invoke `await eval(load("hear128"))("/absolute/file.wav", 0, 12)`. Use one clip per call if the client omits multiple clips. The script uses ffmpeg and ffprobe and writes no audio to disk.

```js
const dir = "/absolute/path/to/strudel-listen"
store("hearDir128",dir)
store("hear128",String(async (file,start=0,seconds=12,db=0,channel="mono")=>{
  const q = s => "'"+String(s).replaceAll("'","'\\''")+"'"
  const args = ["python3",load("hearDir128")+"/scripts/hear.py",file,"--start",start,"--seconds",seconds,"--db",db,"--channel",channel]
  const r = await tools.exec_command({cmd:args.map(q).join(" "),max_output_tokens:2300000})
  if(r.exit_code!==0 || !r.output.startsWith("UklG")) throw Error("Decode failed. Check path, duration and tool output.")
  audio("data:audio/wav;base64,"+r.output.trim())
}))
```

Verify the audio arrived. If omitted, halve duration and retry in mono. The preview is 24 kHz. Check `left` and `right` separately or `stereo` when phase, space or fold-down matters. Inspect full-rate renders for issues above the preview bandwidth. If native input remains unavailable, mark review incomplete, name the unheard material and continue any useful analysis. Never invent hearing.

## Coverage and decisions

- Run `python3 scripts/hear.py FILE --plan --seconds 12` from this folder. Hear consecutive overlapping passages in order. Longer clips work where the host supports them. For every received clip append its actual [start,end] seconds to a per-version JSON array in work. Use `--log heard.json` to find uncovered intervals. Include the tail. Keep qualitative notes separately. Start a new log if the mix changes. A log is self-reported.
- First describe the sound that owns the passage, whether you can anticipate the beat through the seam and what you expect next. Replay anomalies with extra lead-in and through the decay. Hear shortlisted sources solo and in context. For references, say which passages were available.
- For complete A/B mixes measure each aligned passage with `ffmpeg -hide_banner -ss START -t LENGTH -i FILE -af ebur128=peak=true -f null -`. Use the final integrated I in LUFS. Trim only the louder preview by quieter I minus louder I in dB with the fourth helper argument. Check for silence and match by ear. Reverse order on a second pass. For a changed instrument keep the rest of the band at fixed gain instead. Do not master the files to the comparison level. A `studio.checkConflict` measurement says where two parts compete. It is not a listening result.
- Hear the final export end to end. Check the delivered codec against that mix at exposed transients, densest returns, seams and tail. Check seek/restart and the actual studio for omissions. Give timestamped findings, file versions and exact coverage. If checking app audio via a system capture, isolate the music and avoid unrelated audio. Respect the user’s mute and volume settings.
