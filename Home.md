# Getting started with bulb
### by Kelcey Swain
You will need two things on your laptop:

1. SuperCollider
2. Git

SuperCollider is a programming language and audio environment which allows you to do pretty much anything you want to do in realtime. It is incredibly powerful and therefore has a very steep learning curve. We will be using it as the basis of bulb because it is free and I know how to make cool stuff in it. Hopefully, by using it you will get to grips with some of the basic ideas behind it, and I will explain things as we go along. However, if you are really eager, then there is a very good book called [The SuperCollider Book](http://supercolliderbook.net/), and there are great tutorials built into the SuperCollider IDE.

Git is a distributed revision control system. It is widely used for the sharing of open-source software, and is primarily designed for collaborative coding. We will mostly be using it to share the "pieces" that we are going to play. 

Once you have these two things you will need to create a github account in order to update and change things on our repository. `README.md` contains the information (and the technical audition information).

In the main bulb directory I have included three `.sc` files which are purely demos so you can test everything works. Open one of them in SuperCollider. SuperCollider is an evaluated language, which means you must tell it which bit of code you want to "run". If you try to run anything within a set of single brackets it will automatically try to run everything in those brackets, regardless of what line it is on. For example:
```
(
x = 1 + 2;
x = x * 2;
)
```
will first evaluate x to be equal to 3, and then it will multiply it by 2. SuperCollider should therefore post `6` in the window on the right, as this was the last thing it evaluated.

But before that works, SuperCollider must have a running server. SC is a split between a server and a client. What you see on your screen is the SuperCollider Integrated Development Environment (`scide`) which is a client that talks to the audio engine (`sclang`). `sclang` does all the actual work. In order to tell the computer to run the server, the first thing you must do in SuperCollider is evaluate the following:
```
s.boot;
```
By default `s` is the server and you are telling it to boot.

## SC Tutorials
In the help window on the right hand side, under the section titles "Getting Started" is a link called "Getting Started tutorial series". I suggest you spend some time working your way through this, it will make everything easier.