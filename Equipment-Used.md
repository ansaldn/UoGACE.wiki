# Equipment Used

Here you will find any and all pieces of hardware and software used to make this work. There are many different ways to achieve the same goal but to be safe we've included every detail to prevent any errors

## Hardware Pt. 1
Part 1? Yes, well we thought it best to split the hardware into parts, what you need to code + what you need to test. All of the code can be ran through IDEs but not all of the code can successfully be seen working even if it does compile within an IDE. So this section is purely the equipment needed to install and use an IDE.

### Laptop/Computer of choice
Depending on how you code you would already have a personal computer of some sort. However, dependant on your operating system (OS) you may find some things are easier to do than others.

Our team used:

MacBook Pros (MacOs)  
Custom Built PCs (Windows 10)  
Raspberry Pis 3+*  (Terminal/Raspbian)

The hardware does not matter but the operating systems might. To simplify, MacOS is a Linux based system, this means a lot of the commands meant for the raspberry pi are transferrable. To recreate these commands to Windows, a few packages may be needed. However, for the sake of simplicity, we advise anyone taking on this project to use Visual Studio Code and install the linux command extension. It is the simplest way to recreate most of the commands without needed to install any packages manually. For the rest of this Wiki and unless otherwise mentioned, we will assume that you're either using a Linux based device (Raspberry Pi or Mac) or using Visual Studio Code with the relevant packages installed.


## IDE
Here is a list of the IDEs used to create this project and descriptions to how they have been used.

### [Visual Studio Code](https://code.visualstudio.com/)
Visual Studio Code (VSC) has been a major helping hand, as there are multiple languages used (explained below), it is a great all-in-one editor that can also run code locally before staging and pushing updates to GitHub.
Visual Studio Code is available on both MacOS and WindowsOS and can be found here: https://code.visualstudio.com

Extensions for VSC:
Git (inbuilt during installation unless custom installation is chosen and thus unticked)
Python by Microsoft
Linux Commands (Used for the VSC terminal)

### [Atom](atom.io)
Is is a great editor aimed at those who are confident in their coding abilities. Atom doesn't run code natively but has a great visual interface for code and also has git features built natively. GitHub is natively built in and only requires authentication to access git related commands e.g. push. Code can still be cloned and edited as is.

Extensions for Atom:
Prettify - To make your code look... well... pretty

## Hardware Pt. 2

Yes, you made it! Part 2 indeed. We recommend using the best combination from above to recreate or test this project i.e. MacBook Pro and VSC or Windows PC with Atom. However, for the hardware to follow in this section, there is not much leeway in terms of things that can be skipped out on. You now have the ability to compile and run code but have no means of translating it to anything physical. Hence this section.

### Network
The network connects all of the nodes to each other allowing for communication throughout any active discoveries.

The Network consists of:  
Raspberry Pi 3+ (or better) - Older Raspberry Pis can be used but require a wired connection to achieve the same results.


### Bases
As mentioned previously, this project has 2 bases, the idea behind only 2 bases is having a 'Point A' and a 'Point B'. The goal is to be able to scale this up to have multiple bases and means of connecting them.  
Each Base consists of:  
1 robotic arm  
1 camera  
A Jetson nano - A Raspberry Pi with extra graphical performance

### moonBuggy -- NOT COMPLETE --
Intro to moonBuggy hardware. 

The moonBuggy consists of:
#PARTS LIST HERE#
