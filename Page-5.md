# Low-Level Language: Assembly 

By: Katie Nicanor


Now a days there are many programming languages: C++,Python, C#, Java, Java Script, HTML, just to name a few. These languages help us be able to write code to build programs such as websites, games, social media platforms, etc. But how do they do it? How does the computer know what to do if I write, for example 'print("Hello World")'. Well it doesn't. The computer knows one language which is called Machine Language, which is in binary. To understand how we can have so many languages when the computer knows one we have to go back to the olden days where programmers coded using binary code. 
<br/> 

Binary code uses 1s and 0s, which as you can imagine it can get very complicated really fast. Programmers used to write pseudo code,which is just a description of the steps that they want the computer to do in a plain language, then had to translate all of that to binary machine code. Programmers then began to develop a slightly higher level language that was more readable, which is known as Assembly Language. That was the first low-level language to move us away from 1s and 0s. It was written as a text file which had to be translated to machine code using the Assembler so that the CPU knew how to execute it. Now to see how truly groundbreaking this was, we can take a look at a simple task like a = b+c : 

|  Tasks     | Machine Code   | Assembly   |
|------------|----------------|------------|
|Load B into working memory| 0010 1011 0001 | LOAD R11,B |
|Load C into working memory| 0010 1100 0002 | LOAD R12,C |
|Add B & C | 1011 1101 1011 1100 | ADD R13,R11,R12 |
|Store the result | 1100 0011 1101 | STOR R13,A |

Assembly is a lot more user friendly which inspired programmers to develop languages that were far more efficient and effective. Higher level languages are easier to work with and allow programmers to just deal with the problem at hand. However, the assembly language is still beneficial to use today, but not many programmers use it. The reason can be seen when comparing both languages. Printing out "Hello World", for example looks like this is Assembly:
<br/>

```
section	.text
   global _start     ;must be declared for linker (ld)
_start:	            ;tells linker entry point
   mov	edx,len     ;message length
   mov	ecx,msg     ;message to write
   mov	ebx,1       ;file descriptor (stdout)
   mov	eax,4       ;system call number (sys_write)
   int	0x80        ;call kernel	
   mov	eax,1       ;system call number (sys_exit)
   int	0x80        ;call kernel
section	.data
msg db 'Hello, world!', 0xa  ;string to be printed
len equ $ - msg     ;length of the string
All of this executes "Hello world" 
```
Whereas in a high-level language like Python it looks like this:
```
print("Hello World")
```
>"Assembly Languages have direct, one-to-one mapping to machine instructions. But, a single line of a high-level programming language might result in dozens of instructions being executed by the CPU"

High-level languages are written in a compiler, which then translates your code into machine code. Compilers today are very efficient and are able to hide all the "under the hood" coding that we no longer have to worry about. It is easy to see why we gravitate more towards high-level languages. Assembly language is still beneficial today for jobs like cybersecurity. If a hacker can attack a computer in its simplest form it can cause a lot of damage. It can also be beneficial to see how assembly code is written to gain a better understanding of how a compiler works and how computers run "under the hood". 
<br/>

Assembly language was the start to high-level languages which have allowed us to progress more efficiently. Assembly code can make programmers appreciate the high-level languages efficiency and understand programming even better. It's a good language to learn depending on what kind of job you are doing or if you're using C++. 
<br/>

To start learning Assembly click here -> https://www.tutorialspoint.com/assembly_programming/assembly_basic_syntax.htm 

#

[Home](https://github.com/chanelbumatay/IT115-Highlevel-Lowlevel-Languages/wiki)

[Table of Contents](https://github.com/chanelbumatay/IT115-Highlevel-Lowlevel-Languages/wiki/Table-of-Contents)

[References & Resources](https://github.com/chanelbumatay/IT115-Highlevel-Lowlevel-Languages/wiki/References-&-Resources)

[Contact Us](https://github.com/chanelbumatay/IT115-Highlevel-Lowlevel-Languages/wiki/Contact-Information)