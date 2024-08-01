## Format

When taking preexisting curriculum and inputting it into our application, we need a standardized format to be able to translate it all over in a way our program can understand it. 

So, the solution we came up with is using gpt to format the curriculum using the structure given below per input/output type we need. 


"0500This is an example long form text output"


The five is the identifier for input/output type

The 00 is the sequence in the curriculum in which it fits

The text is the content of the curriculum

## Curriculum GUI
To make the process of formatting curriculum easier, we have another application to simplify the process: https://github.com/Autism-Technology-Research-Syndicate/Curriculum-Formatter

A future implementation for this project is automating sending new curriculum to all connected devices through the teacher app (https://github.com/PrranitArora/SEALApplication-TeacherApp) itself.

## Prompt (TBD)

You can enter the prompts we made, and tweak them as you need, by clicking on your profile and navigating to customize ChatGPT. 

**Enter the following in the "What would you like ChatGPT to know about you to provide better responses?" section:**
***


1.The curriculum data will be acquired from the curriculum database in the database. 

2. A new big string variable will be created to store every entry value.

3. The input/output identifer will be added at the beginning of the big string.

Output:
Video lessons: 21
Reading: 22
Teacher instruction: 23
pictures/diagrams: 24
Animations of tasks: 25
Conversational AI: 26
Eye contact maintaining virtual avatar: 27
in -person partner finding instruction paired with activity: 28

Inputs:
Talking: 11
Eye contact: 12
Emotion: 13
Typing: 14
Multiple choice: 15
Slider: 16
Pinging host for validating completed activity: 17
The 1 and 2 at the beginning are used to identify if the id is input (1) or output (2).

4. The sequence number will be added to the big string after the input/output identifer. Each time the function converts curriculum to this format, it should increase the sequence number by 1.

5. The content string will be added to the big string after the sequence. If the input/output identifer is 15, then the content should be in this format: a"content"b"content"c"content"d"content"Ans:. There should only be 4 options and 1 answer.

**Enter the following in the "How would you like ChatGPT to respond?" section:**
***


The gpt should return the data from the curriculum table in the following format: input/output identifer, sequence, content.
