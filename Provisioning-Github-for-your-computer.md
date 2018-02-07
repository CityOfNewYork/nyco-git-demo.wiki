In order to start using Git and Github you'll need to install Git and configure the proxy for either MacOS or Windows.

# MacOS

## Xcode
Get the team Apple ID to install Xcode. Once installed, agree to the Xcode License by running the command below;
```
sudo xcodebuild -license
```

## Github

You will need to install git initially. Go to your terminal and type `git`. It will prompt you to install git.
You will then need to add a proxy to your global configuration;

```
git config --global http.proxy <proxy-here>
```

When you initially go to clone a repository, you will be asked for your username and password. Do not enter your password yet. A better practice would be to create a new developer key specific to your computer. Once you do that, enter your username and the newly generated key. The cloning process should continue after that.

# Windows