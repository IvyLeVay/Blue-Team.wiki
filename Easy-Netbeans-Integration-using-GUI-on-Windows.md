# Easy Netbeans Integration using GUI
###### I figured that it might be easier for some to get started if netbeans was set up for the project. At the same time I am showing how this is done in the GUI. I like the GUI version because it helps me visualize better what it is I am committing and viewing the changes that others have committed. This is for Windows only so I'm sorry to those that use Mac OS X (Although github makes the same application for OS X, so you could use this guide) and very sorry to those that use Linux (This is terminal world, get used to it). 

###### If you are more comfortable doing it with a terminal then please post a wiki article using that method.
***
### Create a Netbeans Project
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/a3566e03-1605-4f0a-9f7e-c5aa12ce7ada/2015-04-11_1546.png)

Fill in the information:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/5f4fd99b-9582-41f1-b36a-453cb91822ef/2015-04-11_1546.png)

You should have this for project files:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/347ddc58-2a18-4b7c-a276-c94ce250328c/2015-04-11_1548.png)

Leave netbeans alone for now while we get the project files from Github.

### Download Github for Windows
[Download link for Github for Windows](https://windows.github.com/)

Once downloaded, run it and it will ask you to login.
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/1ac93154-70f8-4e55-a304-ef2091bb7bac/2015-04-11_1550.png)

When adding a repository, if it already exists on Github, you want to clone it to your computer:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/581c8486-ae12-4f6c-a356-740c79d8dd51/2015-04-11_1551.png)

This is the most important task, you must select the same location as the project you created:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/f260b1a9-a608-4d52-a5f9-8c06ce7174a8/2015-04-11_1558.png)

Successfully cloned:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/b009f674-face-4fd3-b40b-f0ecb5334812/2015-04-11_1600.png)

If you want to verify in your file explorer:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/e436f8ac-ddb1-4def-bd1a-0dcaa72db151/2015-04-11_1601.png)

Now we have to tell Netbeans to use that folder as the source package:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/134026e5-cc22-4f95-b439-4478272887fc/2015-04-11_1603.png)

Remove the default src folder and add the Blue-Team folder we cloned from Github:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/dc2fbff2-4ecb-496b-a5a2-34d6df3c85fe/2015-04-11_1605.png)

Select Blue-Team as the source folder:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/ba1748d7-d202-49ab-b673-634a689d30e3/2015-04-11_1608.png)

Confirm you have these settings:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/01968059-d5b3-453b-8cf8-4dcecf639d37/2015-04-11_1609.png)

If you look in the projects tab, you will see Netbeans automatically searched the folder and added all the classes for our project:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/cce9e2de-be06-4794-bd46-230f6129c9ef/2015-04-11_1611.png)

Now we test to make sure everything runs, the first time you click run it will ask you what file is the main class. Of course you want to choose Main:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/1fae4f06-7209-4a9e-a1ba-7de47c4b6a4e/2015-04-11_1613.png)

If everything works, you should get a BUILD SUCCESSFUL message and you are ready to get coding:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/f63268aa-10fc-4ba7-91fe-903c9869a453/2015-04-11_1615.png)

## Committing your code back to Github
When you have made some changes and are ready to submit them back to Github for the rest of the group to view and use them, you go back to Github for Windows.

Before you do anything check the Sync button on the top right corner, if you see any numbers that means other group members have made some changes, you want to sync those changes before you submit your own. To do that, just click Sync:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/e5b890e7-df40-4268-84b3-9fc1bf232681/2015-04-11_1624.png)

After that sync is done, you will notice you have uncommitted changes. These are the changes in the code that you have edited on your computer. To begin adding them back, click Show:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/c47cc67d-edcc-4420-bfaf-ea9cd8ed5e5b/2015-04-11_1617.png)

Add a message explaining the changes you have made and click Commit to master:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/98e1178a-93f8-48ae-a490-0f34645e30f9/2015-04-11_1620.png)

After you have committed the changes, you will now notice it says Unsynced changes. It is now time to press the Sync button to push your changes back to Github so that the rest of us can see what you have done:
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/4dadc9a7-2e36-4928-89ba-1a183f78a80a/2015-04-11_1622.png)

GREAT SUCCESS!
![](http://content.screencast.com/users/Quizy101/folders/Jing/media/76e11c9f-9424-4ab8-88d2-6f7e07be2258/2015-04-11_1649.png)

### That's it! I hope this helps you get started. 
### If you have any questions please contact me in class or on facebook.