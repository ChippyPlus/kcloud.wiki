# Privilege levels


|level|meaning|supported endpoints|
|-|-|-|
|MAT|Access to math endpoints| /math/*|
|ARI| Access to type AI endpoints | /ai/*|
|FUC| Access to function endpoints| /functions|
|FUU| Access to function uploading| /functions/upload|
|FUD| Access to function downloading| /functions/download|
|STO| Access to storage endpoint | /storage |
|STU| Access to storage upload | /storage/upload|
|STD| Access to storage download | /storage/download|
|CRK| Access to encryption key creation | /crypt/generatekey/*
|CRE| Access to encrypting data from a key | /crypt/encrypt/*
|CRD| Access to decrypting data from a key | /crypt/decrypt/*
|GEU| A generic upload for all endpoints | /*/upload
|GED| A generic download for all endpoints | /*/download
|ALL| Access to everything of all endpoints | *

