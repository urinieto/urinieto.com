---
title: "New Version of the Harmonix Set, With Easier Audio Access"
author: uri
type: post
date: 2026-12-29T10:20:00-08:00
url: harmonixset-youtube
draft: false
thumbnail:
  src: "/wp-content/uploads/2026/harmonix-poker-face.png"
  alt: How a YouTube video becomes the version of the game
categories:
  - MIR
  - opensource
  - datasets

---

The [Harmonix Set](https://github.com/urinieto/harmonixset) has a new version, and it's now much easier to get audio for it!

Back in 2019 we [released](https://ccrma.stanford.edu/~urinieto/MARL/publications/ISMIR2019-Nieto-Harmonix.pdf) beats, downbeats, and structural segments for 912 pop songs, annotated by the folks at [Harmonix](https://www.harmonixmusic.com/).
We couldn't (and still can't) release the audio due to copyright, and getting the songs yourself was not enough: these recordings were edited for video games, so many of them have cuts, repeats, or even a different speed.

Take _Poker Face_, for example. The version in the dataset has three cuts:

{{< img src="/wp-content/uploads/2026/harmonix-poker-face.png" alt="The YouTube video of Poker Face lasts 3:34. After three cuts of 56, 8, and 8 seconds, it becomes the version of the game, of 2:23" width="700" >}}

So we matched every track to a YouTube video, and figured out how to turn one into the other: what to cut, what to repeat, and how much to speed it up.
These edits are now part of the dataset, and two commands give you audio that lines up with the annotations:

```
pip install -r src/youtube/requirements.txt
python src/youtube/build.py
```

And it works quite well:

- **99.7% of the beats are within 20 ms** of the original recordings.
- **99.6% of the original audio is there**. Only 5 of the 912 tracks have less than 95% of it (and these are skipped unless you ask for them).
- **Music segmentation barely notices**: we ran 16 algorithms from [MSAF](https://github.com/urinieto/msaf) on both the original and the rebuilt audio, and no average score changed by more than 0.014. (Individual tracks can change more than that, so compare averages.)

We also replaced 288 YouTube links that were dead or not a great match, and fixed the metadata of 19 tracks that were labeled as another song, artist, or release.
And if you already have your own copies of the songs, we now include [loudness curves](https://github.com/urinieto/harmonixset/tree/main/src/youtube#validating-an-alignment) of the original recordings, so that you can check whether yours line up.

One important note: this is for **research purposes only**. The dataset doesn't include any audio, and you should obtain a license for every song individually.

Huge thanks to Matt McCallum, Matthew Davies, Andrew Robertson, Adam Stark, and Eran Egozy, my co-authors in this dataset, and to everyone who has used it and reported issues over the years.

Here the links:
- 💻 Code and data: https://github.com/urinieto/harmonixset
- 📄 Paper: https://ccrma.stanford.edu/~urinieto/MARL/publications/ISMIR2019-Nieto-Harmonix.pdf

Enjoy, titans!
