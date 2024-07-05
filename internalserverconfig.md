# Server configuration



## KCLOUD_HOME 
The `KCLOUD_HOME` is a env variable that controls where all the internal kcloud files go. 
This includes`

|location|function|
|-|-|
| $KCLOUD_HOME/logs       |This is where all the logs of the server go. (Not the Ktor logs. That goes in the console/terminal)|
| $KCLOUD_HOME/functions  |Where the server stores all the serverless functions|
| $KCLOUD_HOME/storage.   |The uploaded storage by the user goes here|
| $KCLOUD_HOME/static     |Currently has 0 use|

The default value is `$HOME/.kcloud` but you can change this by adding 
```bash
echo "KCLOUD_HOME=/path/to/your/new/kcloud/home"
```
