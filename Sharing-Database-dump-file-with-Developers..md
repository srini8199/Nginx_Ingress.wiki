## Steps to share Database dump file with Developers.

### When Developer asks for Database dump file
### We have to ask the Developer which Environment and which Database file they need.

After getting answer to those questions,
### Access to storage account and container
### These steps we have to do in Azure portal
1. Login to Azure and find Storage account

   For each environment there will be one Storage account for Database backup, we need to select correct Environment storage account.
2. Select Networking, In Firewall add your computer IP address and save.

   To find IP address search in google What is my IP.
3. Select Containers.
4. Select Postgres container.
5. Ask Developer which date Database Dump they need.
6. Select that zip file and Download.
7. After downloading, extract zip file.
8. It will ask to enter password, we need to enter password.
9. Share only the file that developer has asked.

   we should not share the entire zip file.
10. We need to keep zip file password securely.


