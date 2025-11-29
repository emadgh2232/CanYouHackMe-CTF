# CanYouHackMe-CTF


Welcome To The Offical Write Up for CanYouHackMe CTF ( Tryhackme Platform ).
-----------------------------------------------------------------------------


First of all you need to Set up your virtual environment

<img width="1298" height="601" alt="image" src="https://github.com/user-attachments/assets/07aea14a-7b13-4e92-8056-ae2f5a888ded" />


After that, We can start hacking!

Q1. How Many Ports are open ?

Let's do a basic Nmap Scan.

<img width="850" height="260" alt="image" src="https://github.com/user-attachments/assets/9f3bbe4f-13f0-49b9-9f83-d2bb83186ffd" />

Answer: 2

-----------------------------------------------------------------------------

Q2. What is the verison of port 22 ?

Let's add -sV to our scan.

<img width="998" height="257" alt="image" src="https://github.com/user-attachments/assets/1ccab8a9-cec7-4e9e-9ee4-2e0437c15e55" />

As we can see the verison of port 22 is 7.6p1

Answer: 7.6p1

-----------------------------------------------------------------------------

Q3. What is the verison of port 21 ?

As we can see in the image above the verison of port 21 is 3.0.3

-----------------------------------------------------------------------------

Q4. What is the login method that allows access to an FTP server without requiring a password ?

Answer: Anonymous

-----------------------------------------------------------------------------

Q5. What is the SSH Username ?

Let's check the FTP Server using anonymous login.

<img width="407" height="276" alt="image" src="https://github.com/user-attachments/assets/787ad63d-7f62-4428-ae17-ad690be62a25" />

We're in!

Let check for files using ls -la command.

<img width="724" height="148" alt="image" src="https://github.com/user-attachments/assets/effc31ce-f088-4999-b763-61e5e315ffa4" />

As we can see there is a secret file..

Let's download the file using command "get secret.txt"

<img width="633" height="512" alt="image" src="https://github.com/user-attachments/assets/791262ae-0fd5-4ea3-a9d7-98dd836910a1" />

I think we found the SSH Username!

Answer: Tom

-----------------------------------------------------------------------------

Q6. What is the SSH Password ?

Let's use hydra with the username tom!

Command Usage:
<img width="817" height="81" alt="image" src="https://github.com/user-attachments/assets/13b2db9f-9b43-4cb0-81a1-bd9e07725d9a" />

The result:
<img width="634" height="21" alt="image" src="https://github.com/user-attachments/assets/7e4a40ec-17f2-4373-8bc4-1f8bac21cf04" />

As we can see the password is "iloveyou"

Answer: iloveyou

-----------------------------------------------------------------------------

Q7. Flag.txt

Let's login to the SSH server using username tom and password iloveyou.

<img width="738" height="654" alt="image" src="https://github.com/user-attachments/assets/65330d92-3c60-4676-bb19-9debc6252e49" />

We're in!

Let's search for the flag.txt!

<img width="286" height="39" alt="image" src="https://github.com/user-attachments/assets/85fc0d12-9325-4628-a96a-2cf93b904173" />\

Let's check Tom directory.

<img width="333" height="40" alt="image" src="https://github.com/user-attachments/assets/f4eb3619-cdc9-4866-88d4-6ad3d586a144" />

There is the flag.txt

Use command cat flag.txt to get the flag!











