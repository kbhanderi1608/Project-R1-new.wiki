**1) Intro and Purpose**

* To Install Simple PhotoSite in Ruby on Rails with use of SQLite database onto an Amazon EC2 instance via Docker
* I have installed docker from the docker hub, than I realized that my system does not support Docker and I do not have any other option.
* YOUTUBE URL: https://youtu.be/IXMuzhE5vZU

**2) Demonstration of Application working**

**AWS Management console Screen:**
![aws managment concole](https://user-images.githubusercontent.com/61183198/76010947-92f19f00-5ec8-11ea-9459-d437278caa9d.png)


**EC2 Instance**
![EC2 instance](https://user-images.githubusercontent.com/61183198/76011156-f4b20900-5ec8-11ea-9b9e-ebaa0a0f381b.png)

**Security Group**
![security grp](https://user-images.githubusercontent.com/61183198/76011246-1ad7a900-5ec9-11ea-9ba4-503d1ecac603.png)

**Docker Hub**
It is not be working in my system.
![docker pb](https://user-images.githubusercontent.com/61183198/76011486-83268a80-5ec9-11ea-9e32-856c497ddf82.png)

**Connect to ubuntu in AWS**
![Connect with ubuntu](https://user-images.githubusercontent.com/61183198/76011631-bec15480-5ec9-11ea-8ab9-ac5a553d4113.png)

**Server creating**
Server is not creating have some problem with load data
![Q1](https://user-images.githubusercontent.com/61183198/76011761-faf4b500-5ec9-11ea-9f38-e0a7b2f4ce56.png)

![Q3](https://user-images.githubusercontent.com/61183198/76011877-26779f80-5eca-11ea-9cd4-92f00f79a9ba.png)

**3) Disscussion if anything is not working**

My device does not support Docker. so plan to do with AWS EC2 but at there are some problems of file load and gem installation. I tried to find solution but I could not solved it. And at the last moment I don't have choice to do my project in other devices.

******4)Youtube URL: ******
this is my youtube video link: https://youtu.be/IXMuzhE5vZU

**5) Special ISSUE 1 (what happens when an instance stops running)**
We can export the EC2 instance to S3 bucket list by using Command Line Interface. Just we require a JSON file in which the information is getting stored to run the export command.

**6) Special ISSUE 2 (what happens when you reboot an instance and what can you do?)**
There is one concept called Elastic IPs. We can allocate those IPs and assign it to an instance. After then that we need to update records to point to those elastic IPs.








 

