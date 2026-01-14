Virtual Piano (Processing / Java)
================================

A simple virtual piano application built with Processing (Java).
Supports keyboard playing, recording, playback, and basic sound control.


Requirements
------------
- Windows (recommended)
- Processing 3.0 or above
- Java Runtime Environment (recommended)
- Processing Library: Minim


Folder Structure
----------------
The project folder must be named exactly "Piano".

Piano/
├── Piano.pde
├── background.png
├── playButton.png
├── pauseButton.png
├── volumeButton.png
├── record.piano
└── scales/
    ├── 1.wav
    ├── 2.wav
    ├── ...
    └── hhhh1.wav


How to Run
----------
1. Download and install Processing:
   https://processing.org/download

2. Open Processing.

3. Install Minim library:
   Sketch → Import Library → Add Library…
   Search for "Minim | An audio library" and install it.

4. Open the file:
   Piano/Piano.pde

5. Click the Run button.


Basic Usage
-----------
- Use the computer keyboard to play piano notes.
- Multiple keys can be pressed at the same time.
- Press the Record button to record.
- Press Play to replay the recorded music.
- Drag the progress bar to seek during playback.
- Adjust ADSR parameters to change sound behavior.


Notes
-----
- Recorded files use a custom .piano format.
- Recorded files can only be played inside this program.
- Make sure all image and audio files are present, or the sketch may fail to run.
