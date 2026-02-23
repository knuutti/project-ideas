### 1. LiveSplit integrated load remover component for *Sly Cooper: Thieves in Time*
Inspiration to the project could be taken from Crash TWoC or Crash NST load removers.

Load screen in Sly Cooper: Thieves in Time is very simple to recognize (I did a Python script at some point that only did simple image processing and thresholding for detecting loading screens and that worked very accurately).

Could do either simple thresholding model or a deep learning approach with CNN for example.

--- 

### 2. *Ruusu* live game tracking app
Ruusu is a drinking game for context. The game is very much a probability based, but some tracking for statistics and updated probabilities (for example who is most likely going to drink next) could be cool to monitor.

Could do a simple, static website (maybe update URL to avoid losing data on refresh). Well made web app could even be published and shared for students interested in the game.

---

### 3. Automatic kyykkä video editor
This is a big one. Editing kyykkä videos takes a lot of effort, since you need to find the keyframes to cut the raw video footage to only include the throws (cutting 30 minutes video into 5 minute video). 
Additionally, some informative texts like scores and team names would need to be edited to the video.

In this project, a deep learning model could be trained to detect the keyframes that are used for cutting the video. The number of keyframes is known, so that would be also fed to the model. The model could use both the video data and the audio
tracks, hearing the sounds that come from the throws could help detecting the keyframes. The problematic part could be the size of the videos, since they are typically Full HD 60fps videos for 30 minutes. 

The automatic video editing would be very helpful too, if the scores for each throws as well as the game itself is known, that data could be fed to a program that does the video editing and adds visually good looking infographics on screen.




