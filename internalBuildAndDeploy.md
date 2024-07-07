


## Get started // INPROGRESS NOT COMPLETE

### Prerequisites:
You will need the following packages and tools for the install.
* openJDK 11 or later (look for the "11.0.2 (build 11.0.2+9)" on https://jdk.java.net/archive/ and download for your platform)  
If your on linux(debian based) you can also do a ` sudo apt install openjdk-17-jdk-headless`
 
### Run the server! 
1) Confirm you have java
```
java --version
```
It should look something like this
```
openjdk 11.0.23 2024-04-16 LTS
OpenJDK Runtime Environment Corretto-11.0.23.9.1 (build 11.0.23+9-LTS)
OpenJDK 64-Bit Server VM Corretto-11.0.23.9.1 (build 11.0.23+9-LTS, mixed mode)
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