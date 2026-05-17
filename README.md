# Milesight-Gateway-
Link to setup Milesight Gateway 
URL = https://www.youtube.com/watch?v=9xqXTXeq93E


#Contents 
Milesight gatewaysetup documentation	2 
Register gateway to ttn console	2 
Connect Milesight LoRaWAN Gateway to The Things Stack	3 
Creating a basic station	5 
Connecting to CUPS	6 
Connecting to an LNS	7 

Milesight gatewaysetup documentation 
 
You can also watch the tutorial here: 
https://youtu.be/9xqXTXeq93E?si=cu07hj6IBhDoOIEH 
Register gateway to ttn console 
Go to The Things network console and click on gateway. Click on register gateway 

  <img width="975" height="255" alt="image" src="https://github.com/user-attachments/assets/9e9600da-6b5b-4f18-8643-5fd98a870808" />

#Enter gateway EUI and click confirm and add additional information  

<img width="975" height="479" alt="image" src="https://github.com/user-attachments/assets/6a26361a-8f66-4eeb-b49f-f0562eb01296" />


<img width="947" height="480" alt="image" src="https://github.com/user-attachments/assets/f7a993db-4aca-47c0-8051-a74ea6356878" />


<img width="694" height="355" alt="image" src="https://github.com/user-attachments/assets/dd717172-d4c7-4499-99fd-50ec7a363acd" />
 
Connect Milesight LoRaWAN Gateway to The Things Stack 
Connect to the milesight gateway wifi 

<img width="280" height="312" alt="image" src="https://github.com/user-attachments/assets/290aed4b-1d46-44ec-bb7b-2a64d610ae81" />

Go to chrome and type in the IPaddresshttps://192.168.1.1 to access the web GUI. Enter the username and password, then click “Login”. 

<img width="853" height="393" alt="image" src="https://github.com/user-attachments/assets/f27fb901-c0b6-4f72-918c-27a44afbe1c2" />

After logging the web GUI, youcanview system information and perform configuration of the gateway 

<img width="862" height="311" alt="image" src="https://github.com/user-attachments/assets/b2226780-e06c-4dcb-9824-38aaa2eda60e" />

Go to packet forwarder. In multi destination - Disable embedded ns by clicking on the pen symbol on embedded ns 

<img width="789" height="373" alt="image" src="https://github.com/user-attachments/assets/ab5bde87-bdfb-42a4-b4f8-4a2546f9127d" />

#Creating a basic station 
Create a new destination by clicking on the add button. Select basicstation Click save 

<img width="975" height="797" alt="image" src="https://github.com/user-attachments/assets/0356e716-9475-4624-98cc-821e52f5e1a9" />

Connecting to CUPS 
url : https://eu1.cloud.thethings.network:443 
go to this url to download the ca file: https://www.thethingsindustries.com/docs/concepts/advanced/root-certificates/ you can download the file from here: click here on isrg rootX1 

<img width="883" height="300" alt="image" src="https://github.com/user-attachments/assets/2fe5e0b3-043d-4d57-9f55-957ed9e587e9" />

Change the file format to .trust 

<img width="975" height="304" alt="image" src="https://github.com/user-attachments/assets/1ffd469d-5993-41dd-b4a0-ab242db843f0" />

Import the trustfile 

<img width="797" height="341" alt="image" src="https://github.com/user-attachments/assets/b0c52522-978e-4d14-a999-82a62a1eb6b5" />

Import the cups api key you just downloaded. 

<img width="975" height="459" alt="image" src="https://github.com/user-attachments/assets/ea30912e-6bf9-4164-9d08-1642eca08be4" />

#Connecting to an LNS 
url: wss://eu1.cloud.thethings.network:8887 
CA Files(*trust): you can use the same trustfile 
Client keyfile(*key): use the LNS key you downloaded before.  

<img width="823" height="433" alt="image" src="https://github.com/user-attachments/assets/679e3628-5aea-4a74-bf0c-99d6cba0b5cd" />

Click save and apply. 

<img width="780" height="313" alt="image" src="https://github.com/user-attachments/assets/ade12fde-9045-4b30-a43e-bc94241e9f27" />

Now go to TTN console the gateway will show it is connected 

<img width="919" height="442" alt="image" src="https://github.com/user-attachments/assets/9330c9bd-f471-4977-886c-cc119648b0b2" />

