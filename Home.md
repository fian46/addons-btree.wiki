# **Welcome to the addons-btree wiki!**
Warning : is this the best way ? No. Nothing is perfect. The plugins is designed based on my game, i like to make it simple and throw the programming best practices out of the window. It have some of flaw in it but in my case it is perfect. You don't have to use this if it make your day bad. Try it it in 15 minutes if you don't think it fit your case please move along don't waste your time.
 
## 1. Instalation
clone or download the addons folder and put it on your project, then activate the plugins in project settings

![files](https://user-images.githubusercontent.com/13792627/70871831-8014b000-1fe6-11ea-9cce-1567ac182da7.png)

![setting](https://user-images.githubusercontent.com/13792627/70871854-bbaf7a00-1fe6-11ea-9892-4252e90f2ab1.png)
## 2. Concept
* it is just a behavior tree there is no magic here you need to learn the concept, search it on the internet.
* the addons work only with single script but you can combine multiple tree in one parent. for example you can separate animation tree from logic tree

![mtree](https://user-images.githubusercontent.com/13792627/70871940-63c54300-1fe7-11ea-9f53-676c5f893423.png)
## 3. How to use
* in any node add BTREE node as it children. that node must have a script ! or the plugins will error.

![create](https://user-images.githubusercontent.com/13792627/70872028-52c90180-1fe8-11ea-80bc-b39dc606cb62.png)
* select BTREE node and switch to tree editor window

![5](https://user-images.githubusercontent.com/13792627/70872090-c10dc400-1fe8-11ea-8213-fe517ce4b4ff.png)
* you also need a node to connect to the root or it will not running
* to create a task / leaf node, you need to make a function with name start with "task_*()". for example to scan input the function name can be something like  "task_capture_input(task)" the function also need to accept one argument. this argument is flow control
* the "task" argument for every task you can call succeed() to complete success or failed() to complete failed. if you not called anything then the task status is running. that means in the next tick it will called again until you call succeed() or failed(). to determined a task is init or not you can call is_init() in control flow. if true then the node is initialized, this is useful for a task that required such need to initialized something before for example computing a path.

![6](https://user-images.githubusercontent.com/13792627/70872235-e949f280-1fe9-11ea-8f5b-67c9a7834b4c.png)

![7](https://user-images.githubusercontent.com/13792627/70872236-ecdd7980-1fe9-11ea-9da8-b0268c318b25.png) 

* You can also passing argument to the task from the tree editor. this is useful when creating some kind of dialogue system for NPC or to play some animation.

![8](https://user-images.githubusercontent.com/13792627/70872323-958bd900-1fea-11ea-931c-2bc5f400c58f.png)

![9](https://user-images.githubusercontent.com/13792627/70872347-cbc95880-1fea-11ea-8482-ba94b1a3a28f.png)

* You can look up the rest of the node behavior by hover your mouse. there is tool tip you can use. also there is help button to explain some basic control like copy node, delete node and saving stuff.

## 4. Debugger
* You can visualize current running btree instance in your game by click debug button, but your game must running first or debugger will not show anything.
* Currently you only can see the status but if you need any fancy thing, please create an issue.
* Debbuger
* ![d1](https://user-images.githubusercontent.com/13792627/93017110-b1afbb80-f5f8-11ea-8c23-c07525fd1a19.png)
* ![d2](https://user-images.githubusercontent.com/13792627/93017112-b2e0e880-f5f8-11ea-93d6-a3826869f878.png)
* debugger will not work with mobile currently, only local machine is supported
* you can pause a btree during debugging by pressing pause
* you can step a btree during pause by pressing and hold step button
* to perform hot reload go to BTEditor when game is running and change stuff after pressing save or CTRL + S it will update the game entirely. not only the running tree but also the same tree after it get instanced.

## 5. Tutorial
* The tutorial is credited to this Youtube channel  [Vic Ben](https://www.youtube.com/channel/UCKfmrrk5hcgKiPHKN6mi4HA)
* This is a great tutorial how to use the plugins [Video Link](https://youtu.be/HEnKCJ9AQ9E)
* Again i have to thank to the Vic Ben to make this video.