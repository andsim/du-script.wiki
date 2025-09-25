**How to Setup startup in Windows (non Native version) Docker only**


<img width="1857" height="1132" alt="image" src="https://github.com/user-attachments/assets/6c20a75e-0d7a-414c-9dc7-43024b0df97e" />


# setup
1. run Alwaysup (*if you dont have this see [link](https://github.com/andsim/du-script/wiki/Alwaysup))
2. click on tool with + icon
 


<img width="1857" height="1132" alt="image" src="https://github.com/user-attachments/assets/f760a3fc-f399-40ca-b0cc-70c6f0475f04" />


then fIll in 


<img width="561" height="755" alt="image" src="https://github.com/user-attachments/assets/ea6cb90e-9cb0-4cc1-aac8-c70f34b02073" /> 


make sure you get instantrestart.bat and docker-checker.bat from my git and put in your scripts folder of MYDU 


3. use the instantrestart.bat as application 
4. Start in Directory **must be filled**: not in script folder need to be in root folder of MyDU, so this ensure startup properly 
5. skip logon goto Restart 
6. turn off first checkmark box at top 


<img width="540" height="762" alt="image" src="https://github.com/user-attachments/assets/e4f54e6a-ddc4-4a3b-b86a-c96e528a7dab" />


7. then goto startup tab then follow the blue checkmark should enabled in picture below


<img width="547" height="756" alt="image" src="https://github.com/user-attachments/assets/33491093-11cd-4709-97aa-5371586305e7" />


8. and test to be sure it work
 


what it should do is
1. run docker command to see it ready if not it will loop it until ready
2. then will run down.bat incase your system crash or reboot
3. and lastly it run up.bat


here the video live should be work see the link


video: https://youtu.be/tqj-ixAeSpg


