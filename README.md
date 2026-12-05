# Generative film experiments using movie.py</b>

## Invertebrate loops

<a href="insect-loops"><img src="insect-loops/loops/loop-01.gif" width="24%"> <img src="insect-loops/loops/loop-04.gif" width="24%"> <img src="insect-loops/loops/loop-07.gif" width="24%"> <img src="insect-loops/loops/loop-10.gif" width="24%"> <img src="insect-loops/loops/loop-13.gif" width="24%"> <img src="insect-loops/loops/loop-16.gif" width="24%"> <img src="insect-loops/loops/loop-19.gif" width="24%"> <img src="insect-loops/loops/loop-22.gif" width="24%"> <img src="insect-loops/loops/loop-25.gif" width="24%"> <img src="insect-loops/loops/loop-28.gif" width="24%"> <img src="insect-loops/loops/loop-31.gif" width="24%"> <img src="insect-loops/loops/loop-34.gif" width="24%"> <img src="insect-loops/loops/loop-37.gif" width="24%"> <img src="insect-loops/loops/loop-40.gif" width="24%"> <img src="insect-loops/loops/loop-43.gif" width="24%"> <img src="insect-loops/loops/loop-46.gif" width="24%"></a>

Loops of single invertebrates pulled from the generative films: each is a run of consecutive photos of the same animal, so they drift in and out of sync. All 48 are in [`insect-loops/`](insect-loops).


--------------------------------------------------------

Generative001.ipynb :
Basic downloading and randomised cutting using youtube-dl and movie.py

Generative002.ipynb :
Concatenating all films in a directory

--------------------------------------------------------

Dancing knight.ipynb :
Automated cutting of a knight dancing in time to music (just an updated version of moviepy demo)
https://zulko.github.io/moviepy/examples/dancing_knights.html

--------------------------------------------------------

Videogrep with moviepy.ipynb :
Methods for cutting (an updated version of moviepy blog post)
https://zulko.github.io/blog/2014/06/21/some-more-videogreping-with-python/

## Videogrep: COVID-19 briefings (April 2020)

<img src="videogrep-covid/youtube-dl-with-subtitles.jpg" width="48%"> <img src="videogrep-covid/videogrep-ppe.jpg" width="48%">

Tests from April 2020, in [`videogrep-covid/`](videogrep-covid): a UK COVID-19 daily briefing downloaded with youtube-dl along with its automatic subtitles, then cut into supercuts with [videogrep](https://github.com/antiboredom/videogrep) by searching the subtitles for a word. The screenshots show "PPE", found in 19 places; `filmTest2.py` and `videoTest.py` search for "science". [`test.mp4`](videogrep-covid/test.mp4) is one of the test outputs, and `covid.srt` is the subtitle file used.
