# **epicspeech**

Give your soldiers a rousing speech to epic music.

## **The goal**

Keep your voice volume within the amplitude bands during each part of
the speech music.

## **Parts of a speech**

*(not always in this order)*

1.  **Just words**\
    We we are. Why we've come. Before the music kicks in\
    **\[Volume 1--10 to calibrate microphone levels\]**

2.  **The Stakes**\
    How hard it will be (barely audible strings or piano notes, minor
    turning major)\
    **\[Volume 2--3\]**

3.  **The Fight**\
    We will look back on this day (more bass, sweeping strings or
    trumpets building, marching drums)\
    **\[Volume 4--6\]**

4.  **The Swell**\
    Building to the crescendo (music volume swells up)\
    **\[Volume 5--8\]**

5.  **The Message**\
    THESE THREE WORDS (timpani crash, chorus of the music)\
    **\[Volume 8--10\]**

6.  **The Chant**\
    Crowd repeats the words; music hits a peak, crowd noise goes wild.

7.  **The Teary Moment**\
    Music fades, the clouds of strings part to let the final words land\
    **\[Volume 2--5\]**

8.  **Score Display**\
    Show the player's score, let them enter their name, and show other
    high scores.

## **Backend Mechanics**

### **Song upload and editor**

-   Upload an MP3 file or edit a current song profile\
-   Let the user add time stamps, breaking the song into sections: eg. 0.00-0.50 Just words, the stakes, the fight, the swell, the message, the chant
-   Let the user paste in the speech text into a box below each section. This will be shown for that section during the game.\
-   Save song and profile. There is also the ability to go back and edit this.

### **UI**

-   Top of UI has 3 rectangular boxes.
-   First box is a graph of amplitude. Second box prompts user with instructions. Third box shows the pitch of the voice
-   Main screen will be a box (placeholder image). 
-   The bottom rectangular box contains lyrics for the speech





### **Main mechanics**

Player score is calculated based on how long they keep their voice
within the amplitude box.

## **Future Feature Ideas**

### Idea 1 --- LLM speech generator

    0.00–0.20 Just words: We we are. Why we’ve come.
    0.20–0.50 The Stakes: How hard it will be
    0.50–1.20 The Fight: We will look back on this day

### Idea 2 --- Speech recording

Record your epic speech using your microphone for playback

### Idea 3 --- Character animation

A character wearing a helmet that rides left and right before an army of soldiers with the arrow keys holding up their sword with spacebar


### Idea 4 --- Chorus generator

The “THESE THREE WORDS” from the lyrics are sent to elevenlabs to generate a snippet of audio. This is used to create a chorus of chanting. Eg. WE WILL FISH!


### Idea 5 --- Minion mode

Minion! Once the player realises they don’t have to get the words right, just the tone, they can speak sim speak or minion into the microphone. 


## Famous Speeches From Movies

Required watching: **40 Inspirational Speeches in 2 Minutes**\
https://www.youtube.com/watch?v=d6wRkzCW5qI
