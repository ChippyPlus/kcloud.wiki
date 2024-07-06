


## Get started // INPROGRESS NOT COMPLETE

### Prerequisites:
You will need the following packages and tools for the install.
* openJDK 17 or later (look for the "17.0.2 (build 17.0.2+8)" on https://jdk.java.net/archive/ and download for your platform)


### Run the server! 
1) Confirm you have java
```
java --version
```
It should look something like this
```
openjdk 17.0.11 2024-04-16
OpenJDK Runtime Environment (build 17.0.11+9-Debian-1deb12u1)
OpenJDK 64-Bit Server VM (build 17.0.11+9-Debian-1deb12u1, mixed mode, sharing)
```
If the openjdk version is higher dont worry.
The `openJDK` is also not required. You may use a diffrent JDK. Eg Amazon Corretto, Azul Systems and Oracle JDK just to name a few. They will all work.
2) get the repo
```shell
git clone --depth 1 https://github.com/ChippyPlus/kcloud.git
cd kcloud 
```

3) run JAR file.
```shell
java -jar build/libs/fat.jar 
```

And your done!!!

One your done you can start configuration!!!
Right over here -> [[for server config|internalserverconfig]]