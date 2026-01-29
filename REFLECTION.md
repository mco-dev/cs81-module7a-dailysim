# Reflection – Daily Schedule Simulator

## What was your approach to designing the schedule?
Explain how you chose your activities and what made them personal or interesting.
I chose my normal daily activities that I do most of my days. Honestly I don't think that they are too interesting because I think that most people probaly perform some the same activities. They are more personal because they are things I actually do with most of my time.

## What was one challenge or unexpected behavior you encountered?
Describe anything surprising that happened when you tested the timing.
I added a 'Done!' message at the end of my activities list. It display at a random interval that falls between 100 and 1000 milliseconds. I had a small problem with making the activities display every second as opposed to displaying the entire array after on second. I had to add a function call and track the number of times it was called by using a variable as a place holder.

## What does this assignment teach you about async code?
Compare this to a regular script that runs top to bottom without delays.
When you use async code, it allows for the rest of the program to contimue to run when the data is not currently available. When you do not use async code, the probram can be significantly bogged down just wating for a response. The more responses you wait for can render your program useless because some of the rsponses may fail in multiple ways.

## What creative element did you add?
Did you add randomization, surprise content, a twist, or other enhancements?
I randomized the setTimeout delay variable. It uses a random integer each time the scrit is run to display the last message.

## How does this project simulate or differ from real-world schedules?
Explain how well your simulation represents how time works in real life.
My simulation represents how a script waits to data to be gathered before displaying it. Without using async code, the program would take the full amount of time wating to data to return instead of continuing with the rest of the code. The leads to bad desing and more than likely a failure because of the delays.