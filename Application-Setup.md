# 🚀 Setup (Application Process for Tizen requirements)

These are the steps the application is taking in order to setup the required Tizen tools

When opening the application for the first time (without Tizen Studio present) it will notify you.  
![image](https://github.com/user-attachments/assets/1b2bbc13-6a30-456b-9974-d9e49a2aa56a)  
Pressing Yes will install the required Tizen tooling, pressing No will close the application!

After you've pressed Yes a new window wil open, showing Installing Tizen CLI...  
![image](https://github.com/user-attachments/assets/912a6824-d904-4588-8bbd-54e36313f2e5)  

Please wait until the actual Tizen installer is opened and executed, this can take a while;
![image](https://github.com/user-attachments/assets/8b5e998d-01f8-4d48-99c8-fb00a69965e3)  

When the Tizen installer is finished it will let you know;
![image](https://github.com/user-attachments/assets/aab7a9f2-3f9a-47a8-a529-ecfeb8cf276c)  
Press enter when asked to

Next up is the installement of Certificate Manager, through Package Manager;
![image](https://github.com/user-attachments/assets/9f6d0efe-9fc3-41f0-b387-4ad71e9037e4)  
Please wait for the procces to finish

Then the latest requirement is installed being cert-add-on, also through Package Manager
![image](https://github.com/user-attachments/assets/7e8a03d2-212a-4351-bb1a-62557cb4fc95)  
Again please wait for the process to finish.


# ⛓️‍💥 Setup Errors

If for any reason the Certificate Manager or add-on won't install through Package Manager, the first step is to check if the SDK is enabled.  
Go to `%LocalAppData%\Programs\TizenStudioCli\package-manager` and open up `package-manager.exe`
It will look something like this.  
![image](https://github.com/user-attachments/assets/9da900f4-b56e-431b-b60b-135bf61cd481)  
_Click the gear ⚙️ icon on the upper right_

Open up **Extension SDK**  
![image](https://github.com/user-attachments/assets/bcd271ed-340e-4d32-a44e-b58f5d472998)  
_Enable Samsung Certificate Extension_

Now from the package manager install the following;
Main SDK -> Tizen SDK tools  
![image](https://github.com/user-attachments/assets/0b67e8fc-63b1-4a7a-a302-14bd95c98107)  

Extension SDK -> Extra's -> Samsung Certificate Extension  
![image](https://github.com/user-attachments/assets/dd999b8d-d4a5-4f9c-92f9-5be250ad749d)