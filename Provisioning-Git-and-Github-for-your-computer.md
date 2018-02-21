In order to start using Git and Github you'll need to install Git and configure the proxy for either MacOS or Windows (and of course, for Github you will need a Github account). To install, follow the instructions below or visit the [Git Docs](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

# MacOS

The easiest way to install Git is to install [Xcode](https://developer.apple.com/xcode/). Get the team Apple ID to install Xcode. Once installed, agree to the Xcode License by running the command below;
```
sudo xcodebuild -license
```

You will need to install git initially. Go to your terminal and type `git`. It will prompt you to run through the installation process.

# Windows

You can install [Git for Windows](https://gitforwindows.org/) for a more easy install. It also comes with a BASH Terminal and GUI. Run through the installation process, then configure your proxy.

## Configure the proxy

You will then need to add a proxy to your global configuration. To find the proxy, open `Internet Explorer > Settings > Internet Options > Connections > LAN Settings > Advanced`. Make sure to copy the host and port present in the first line. Either open the Terminal for MacOS or the BASH that ships with Git for Windows and run the following command;

```
git config --global http.proxy http://host:port
```
Replace `http://host:port` with your proxy.

## Github for Desktop

If you prefer a GUI over the command line, you can use the Git for Windows GUI or install [Github for Desktop](https://desktop.github.com) without root privileges.

You may be prompted to your username and password when you initially clone a repository. Do not enter your password yet. A better practice would be to create a new developer key specific to your computer in your Github Account Settings. Once you do that, enter your username and the newly generated key. The cloning process should continue after that.
