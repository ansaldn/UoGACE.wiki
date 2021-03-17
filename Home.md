# Welcome to the UoGACE wiki!
For our Final Year Project (FYP), it has been decided to create a functioning 'Space Exploration & Base'. The idea is to have 2 home bases, 'A' and 'B'. These bases are identical to each other but they are in physically separate locations. Their function is to obtain and hold foreign objects and if one base has over an 'x' amount of objects they must reduce their load to another base.

Here you will find all you need to understand and even recreate our project.

## Contents
### [Equipment Used](https://github.com/da5905p/UoGACE/wiki/Equipment-Used)
A full list of all hardware used is here plus any details relating to the hardware.

### [Files Needed](https://github.com/da5905p/UoGACE/wiki/Files-Needed)
You can find all the files on this GitHub page but you download them in nifty little packages here - with instructions!

### [Dependancies](https://github.com/da5905p/UoGACE/wiki/Dependancies)
Some of functionality here depends on a certain branch or piece of hardware working in tandem with another. Here you will find any part of this project that overlaps with another section and how to make sure it works

### [FAQs](https://github.com/da5905p/UoGACE/wiki/FAQs)
Any commonly asked Questions will be here and will be updated constantly with answers from anyone of the developers!

## Quick Installation

As the backbone for this project, you will need to install git on all Pis used. To do so, copy this command into the terminal for each Pi.
```bash
sudo get install git -y

```
After installing Git run this command for the Network.
```bash
git clone GitHub.com/da5905p/UoGACE/Network
```

For easy access, all branches have Quick Installation files as a script, after cloning this branch, you can search for the relevant QI scripts to make the process easier.

All Quick Installation scripts are easily accessible within the main branch and in the Quick Installation folder *OR* they can be found in each individual branch under their branch name followed by 'QI.sh' for example: 'networkQI.sh'. To run the scripts simply use the terminal, navigate to the correct directory and type:

```bash
bash '--branchname--QI.sh'
```
where '--branchname--' is the branch in lowercase followed by the letters 'QI' finalised with the file type '.sh'.

Please see [Dependancies](https://github.com/da5905p/UoGACE/wiki/Dependancies) to give you an in depth view of what scripts should be ran on which nodes. If you're not confident in doing so or would prefer a simpler method, you can install all packages on every Pi in use and the code will do the rest.
