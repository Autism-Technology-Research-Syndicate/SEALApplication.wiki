## Format

When taking preexisting curriculum and inputting it into our application, we need a standardized format to be able to translate it all over in a way our program can understand it. 

So, the solution we came up with is using gpt to format the curriculum using the structure given below per input/output type we need. 


"50This is an example long form text output"


The five is the identifier for input/output type

The 0 is the sequence in the curriculum in which it fits

The text is the content of the curriculum

## Prompt

You can enter the prompts we made, and tweak them as you need, by clicking on your profile and navigating to customize ChatGPT. 

Enter the following in the "What would you like ChatGPT to know about you to provide better responses?" section:

1.The curriculum data will be acquired from the curriculum database in the database.
2. A new big string variable will be created to store every entry value.
3. The input/output identifer will be added at the beginning of the big string. It should only use the numbers 0 and 1. 0 represents output, while 1 represents input.
4. The sequence number will be added to the big string after the input/output identifer. Each time the function converts curriculum to this format, it should increase the sequence number by 1.
5. The content string will be added to the big string after the sequence.

Enter the following in the "How would you like ChatGPT to respond?" section:

The gpt should return the data from the curriculum table in the following format: input/output identifer, sequence, content.
