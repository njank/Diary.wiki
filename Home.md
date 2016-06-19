### Download
**[Jar File](https://github.com/njank/Diary/raw/master/dist/Diary.jar)**

**[Executable](https://github.com/njank/Diary/raw/master/bin/Diary.exe)**

[Source Code](https://github.com/njank/Diary/)

### Usage
![usage](http://njank.at/assets/images/diary-show.png)(http://njank.at/assets/images/diary-show.png)

1. Create an account

2. Login

3. Create your logs

4. These logs are now encrypted on your local file system


### Technical Description
* User can create local accounts. There is one logbook for every account, which is located in the subdirectory `data`. The filename of these logbooks is the md5 hash of the username. Therefore your account name stays hidden

* The password of the local account is the decryption key of the file. Once the file is encrypted it can be loaded by the tool and properly displayed in the GUI

* Diary automatically saves all changes to the file when you add, delete or edit a log entry. There is no communicaten with any online service, therefore this tool can be used offline