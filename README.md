![Trace · Anti-spoofing. A face drawn in fingerprint lines becomes a sound wave.](assets/trace.png)

**[Try Trace ↗](https://anti-spoofing.argulab-studio.workers.dev/)** · [Video example](#one-video-two-results) · [What it checks](#what-trace-checks) · [Voice study](#when-a-recording-fools-the-detector)

A travel video can show a real sailboat crossing a lake while a synthetic voice tells the story. How would you tell which part was generated?

**Anti-spoofing** means looking for signs that something presented as genuine was imitated or fabricated. Trace focuses on AI-generated content. It checks images, speech, English writing and video, then shows where the evidence is strong, weak or inconclusive.

## One video, two results

![Illustrative 30-second video. Five frames show a weak AI signal, while the speech track shows a strong AI signal.](assets/video-analysis.svg)

Here the narration shows a **strong AI signal** while the footage shows a **weak AI signal**. Combining the scores would hide that difference. A useful next step is to find the original upload and listen for the same voice.

Trace checks individual frames. It can miss brief edits between samples and changes to lip movement.

## What Trace checks

| Input | What Trace looks at | What to keep in mind |
| :--- | :--- | :--- |
| **Image** | Several crops of a JPG, PNG, WebP or BMP image | A small edit can fall outside the sampled areas. |
| **Speech** | Short stretches of speech in a WAV, MP3 or FLAC recording | Use 1 second to 3 minutes of speech. Music can mislead the detector. |
| **Text** | Sections of English prose pasted directly or read from TXT, DOCX or PDF files | Use at least 50 words for a verdict. PDF pages need selectable text. |
| **Video** | Up to five frames and a separate speech track in an MP4, MOV or WebM clip | Clips can be up to 60 seconds long. Silent clips have no speech result. |

[Open Trace](https://anti-spoofing.argulab-studio.workers.dev/) and upload a file up to 12 MB, paste a passage or enter a public HTTPS link. On a page with several kinds of media, choose which one to check. Select **Analyze content**.

> [!NOTE]
> The demo sends your submission to a hosted service on Hugging Face. Use only material you can share publicly. Keep private recordings, confidential documents and signed links out of the demo.

## How to read a result

- **Strong AI signal** means the sample resembles generated examples. Look for the original before drawing a conclusion.
- **Weak AI signal** means the model found few signs of generation. A convincing imitation can still pass this check.
- **Inconclusive** means the evidence is limited or conflicting. Try a longer passage or a clearer recording.

A score cannot establish who created a file, whether a speaker is who they claim to be, or whether a statement is true.

## When a recording fools the detector

In a test on the [Fake or Real dataset](https://www.kaggle.com/datasets/mohammedabdeldayem/the-fake-or-real-dataset), Trace's speech model caught a smaller share of synthetic clips after playback through a speaker and re-recording.

![The model flagged 1,469 of 2,370 original synthetic clips, or 62.0%, and 99 of 408 re-recorded synthetic clips, or 24.3%.](assets/voice-study.svg)

The model missed **309 of 408** synthetic re-recordings. If someone sends you a voice note recorded from a speaker, ask for the original file before relying on a weak result.

<details>
<summary>How the speech test was scored</summary>

The compact speech classifier made a binary choice at a threshold of 0.5 for every test clip. The chart shows the share of synthetic clips it caught. The web app can also return an inconclusive result.

| Test set | Synthetic clips missed | Genuine clips flagged | Balanced accuracy |
| :--- | ---: | ---: | ---: |
| Original | 901 of 2,370 | 34 of 2,264 | 80.24% |
| Re-recorded | 309 of 408 | 22 of 408 | 59.44% |

Balanced accuracy gives equal weight to the share of genuine clips and the share of synthetic clips classified correctly. These results describe this speech experiment only.

</details>

---

Built by [Laabh Gupta](https://github.com/Laabh-Gupta) · This repository contains the public project overview and illustrations. The implementation and training history are maintained in private GitHub repositories.
