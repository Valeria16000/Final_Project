# Final Project
## A basic analysis of two Colombian TV news broadcasts

This repo contains three Jupyter notebooks I used to analyze the content of two TV news broadcasts.

I looked at how the 7 p.m. newscasts of Colombia's two largest TV news programs (**Caracol** and **RCN**) covered the December 9 attack on the president of Colombia. I wanted to see whether, on the day of the event, these newsrooms were already calling it a *terrorist* attack, describing the attackers as *terrorists*, or interviewing people who used that word. Using the term *terrorist* can suggest bias when the facts are still unclear.

The first notebook downloads the audio from the YouTube videos with `yt-dlp`.

The second transcribes the audio with `faster-whisper`. It loops through the generator of segments that the model returns and writes each one directly to a CSV file.

The third combines the two CSV files into a single table. Each row is one transcribed segment, with columns for its start time, end time, the TV station, and how many times "terror" appears in lowercase. The count also includes words that contain it, such as *terrorista* (*terrorist*) and *terrorismo* (*terrorism*).