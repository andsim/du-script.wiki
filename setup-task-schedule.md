# How to auto start at system boot!

you wondering if you could start your DU Server on system startup \
Yes only if you are using Docker then these script will work 

Setup Task Schedule

1. create new event and name 
2. goto triggers tab \
<img width="796" height="597" alt="image" src="https://github.com/user-attachments/assets/4186bada-b652-4c0b-a8a8-43c065b3c497" /> \
3. click new... 
4. set this as at login on \
<img width="731" height="210" alt="image" src="https://github.com/user-attachments/assets/283ffb5f-0423-49ab-ad86-e5ae4a9b8761" /> \
5. set user u want to login
6. click ok
Next 
1. click on Actions tab
2. click on New...
3. this look like this \
<img width="561" height="617" alt="image" src="https://github.com/user-attachments/assets/71fa1f00-a19d-40a2-b809-58ddd5c6c2de" /> \

**on each actions must follow in this order** \
1. docker-checker.bat \
1. down.bat \
1. and up.bat \
make sure that `Start in (optional):` pointing to the du scripts folder on all of them otherwise it will failed \
should work all windows that docker support on \
<img width="767" height="590" alt="image" src="https://github.com/user-attachments/assets/be75acc5-bd02-4018-9039-6ecc8c377787" />
