# Privilege levels


|level|meaning|supported endpoints|
|-|-|-|
|MAT|Access to math endpoints| /math/*|
|ARI| Access to type AI endpoints | /ai/*|
|FUC| Access to function endpoints| /functions|
|FUU| Access to function uploading| /functions/upload|
|FUD| Access to function downloading| /functions/download|
|FAC| Access to function activating | /function/activate
|FDA| Access to function activating | /function/deactivate
|FUA| Access to everything for functions| /functions/* |
|STO| Access to storage endpoint | /storage |
|STU| Access to storage upload | /storage/upload|
|STD| Access to storage download | /storage/download|
|STA|Access to everything for storage| /storage/* |
|CRK| Access to encryption key creation | /crypt/generatekey/*
|CRE| Access to encrypting data from a key | /crypt/encrypt/*
|CRD| Access to decrypting data from a key | /crypt/decrypt/*
|CRA|Access to everything for crypt| /crypt/* |
|GEU| A generic upload for all endpoints | /*/upload
|GED| A generic download for all endpoints | /*/download
|TGC| Access to the current uptime | /time/get
|TRE| Access to reset the current uptime to zero | /time/reset
|TIR| Access to increment the current uptime | /time/increment
|TDR| Access to decrement the current uptime | /time/decrement
|TSE| Access to set a new current uptime | /time/set
|TAC| Access to all the time endpoints | /time/*
|ALL| Access to everything of all endpoints | *

