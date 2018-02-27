# How to set your work environment ?
If you want to code and test the project, you'll need to install Xamarin, clone the repository and make sure you are able to test the software.
If you already know how to do all of that, you can skip this page.

## 1. Install Xamarin
You need to go to the [Xamarin website](https://www.xamarin.com/platform) in order to download it. Then, run the installer. 
If you already have Visual Studio 2017 installed, it will update it. If you don't, it'll be installed with Xamarin.

Warning : it's going to take a **long** time.

## 2. Clone the repository on your machine

1. Open Visual Studio. If you're installing it for the first time, you'll be asked for your credentials.

2. Then, go to **TEAM** -> **MANAGE CONNECTIONS...**

3. Into **Local Git Repositories**, select **CLONE** :

![](https://github.com/Xaphok/GPlanner/blob/master/Extras/2.PNG?raw=true)

4. Eventually, you'll be asked to activate developer features into the Settings app. Select **DEVELOPER MODE** and **YES**.
[Picture incoming]

5. Back in Visual Studio, click on **MASTER** at the bottom right and select **NEW BRANCH**. You can't directly edit master (to prevent mistakes like ACCIDENTALLY DESTROYING EVERYTHING). Name your branch (the name doesn't matter now) and **CREATE BRANCH**. You just "copied" locally the master branch, and you can edit that copy without any risks.
[Picture incoming]

## 3. How to make a pull request ?

In the previous point, you cloned the repository on your machine. Typically, that when you edit something.
Once you think that your modification is ready for merging with the master branch, 

