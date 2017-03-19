You can create a project in 3 ways:  
 + create follow visual installation tutorial
 + create by cmd phalapi-buildapp
 + create manually
  
## 1.2 Create follow visual installation tutorial
Visit /path/to/PhalApi/Public/install on your browser after unpack PhalApi, for example:  
```
http://dev.phalapi.com/install/
```
Then following the installation step by step:  
  
### Step 0: agree to install
![a pic](https://camo.githubusercontent.com/d25b1f008aae8e7a2ed3499000b054a1039dd5a3/687474703a2f2f6769742e6f736368696e612e6e65742f75706c6f6164732f696d616765732f323031372f303231382f3233303234365f32303566333264375f3132313032362e706e67)  
  
### Step 1: environment check
![a pic](http://7xiz2f.com1.z0.glb.clouddn.com/QQ20151024155015.jpg)  
  
### Step 2: system configure
![a pic](http://7xiz2f.com1.z0.glb.clouddn.com/QQ20151024155030.jpg)  
  
### Step 3: test api request
![a pic](http://7xiz2f.com1.z0.glb.clouddn.com/QQ20151024155041.jpg)
  
### Step 4: finally
![a pic](https://camo.githubusercontent.com/52782ceaf6853a891ce306c3021c492524941d7d/687474703a2f2f6769742e6f736368696e612e6e65742f75706c6f6164732f696d616765732f323031372f303231382f3233303331365f34316139366231335f3132313032362e706e67)
  
## 1.3 Create by cmd phalapi-buildapp
On linux, we can create a projects in serval seconds. 
  
Firstly, we need to
```
$ chmod +x /path/to/PhalApi/PhalApi/phalapi-buildapp
```
  
Secondly, 
```
$ cd /path/to/PhalApi
$ ./PhalApi/phalapi-buildapp MyApp

OK!

```
  
Then you can see a folder named MyApp at /path/to/PhalApi, it looks like:
```
$ cd MyApp/
$ tree
.
├── Api
│   └── Default.php
├── Common
├── Domain
├── Model
└── Tests
    ├── Api
    │   └── Api_Default_Test.php
    ├── Common
    ├── Domain
    ├── Model
    ├── phpunit.xml
    └── test_env.php

9 directories, 4 files

```
 
Meanwhile, here is an entrance under ./Public :
```
└── myapp
    ├── checkApiParams.php
    └── index.php
```
 
Finally, you can also visit it by:
```
http://dev.phalapi.com/myapp/
```
  
## 1.4 Create manually
On windowns, we can also create a project manually. It's easy to do this.  
  
Assume our web root is: F:\xampp\htdocs\PhalApi  
  
### (1) Create an new project folder
For example, we create an MyApp project:  
![QQ截图20150404004219](http://webtools.qiniudn.com/20150411005257_929b7fdc7e966f54608b25c2e17def29)  
  
Then add folder Api, Domain, Model, Common inside MyApp,  
![QQ截图20150404004458](http://webtools.qiniudn.com/20150411005257_9008ecb3491a703442f3522a86ffd624)
  
### (2) Prepare a API
All the API classes should be located at ./MyApp/Api , you can try to develop an simple API, or copy ./Demo/Api/Default.php to ./MyApp/Api/Default.php.  

### (3) Create entrance
In order to visit the API service, we need to add an entrance for MyApp,  
![QQ截图20150404004653](http://webtools.qiniudn.com/20150411005257_e78908f60d6b34c7f932ba15eff1c1a2)  
  
Please remmember to alter the app name in those tow file:  
```
$vim ./Public/myapp/index.php
$vim ./Public/myapp/checkApiParams.php
```
![QQ截图20150404004731](http://webtools.qiniudn.com/20150411005257_92bff2ed15c72380c54dff46ed800544)
  
### (4) Visit it!
Open the follow link on browser,
```
http://localhost/phalapi/public/myapp/
```
And you will see:  
![QQ截图20150404004959](http://webtools.qiniudn.com/20150411005257_33f51b3efcd0938bb7fc36bb813f4808)