# **Sequence for Creating Server side configuration**.
---------------------------
## Create IIS folders.


[[/images/Installation-Server/createiis.png]]



## Create Hard Link / Directory Junction 
`mklink /j private server` `mklink /j public server`
 [[/images/Installation-Server/hardlink.png]]

**N.B.**  You will need to be logged into the Command Prompt as an  **Administrator**.

## Copy compiled/publish server content 

[[/images/Installation-Server/addwebsite.png]]


## Add binding

[[/images/Installation-Server/binding.png]]


## Convert Private and Public to Applications

[[/images/Installation-Server/converttoapp.png]]


## Logging


[[/images/Installation-Server/logging.png]]
[[/images/Installation-Server/logging2.png]]

## Install IIS module for Windows Authentication

[[/images/Installation-Server/installiismodule.png]]


[[/images/Installation-Server/installiismodule2.png]]

[[/images/Installation-Server/installiismodule3.png]]

[[/images/Installation-Server/installiismodule4.png]]

## Install, close and re-open IIS

[[/images/Installation-Server/installiismodule5.png]]

[[/images/Installation-Server/installiismodule6.png]]

[[/images/Installation-Server/installiismodule7.png]]



