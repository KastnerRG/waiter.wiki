# Windows Users
1. Ensure you are on the UCSD network (either on campus or logged in to the UCSD VPN).
2. From the Start Menu, search for `Remote Desktop Connection`

![image](https://github.com/user-attachments/assets/378b0689-b8a5-4d76-97ec-1852fa498e12)

3. Expand the `Show Options` menu

![image](https://github.com/user-attachments/assets/e37d49e4-68ed-499e-8935-cb2e0eae6a43)

4. Enter `waiter.ucsd.edu` into the `Computer` field.
5. Enter your username into the `User name` field.  Do not append `@waiter.ucsd.edu`
6. Ensure the `Allow me to save credentials` checkbox is cleared.

![image](https://github.com/user-attachments/assets/9b9ea625-3698-453b-8cef-6b2f4fc2d68c)

7. Click `Connect`
8. At the prompt, enter your password.

![image](https://github.com/user-attachments/assets/06375c5e-ee32-408f-b08b-71f02bc646de)

# Connecting for non-VPN users
1. `ssh -L 3390:localhost:3389 user@waiter.ucsd.edu`
2. RDP to `localhost:3390`
3. Enter your username into the `Username` field.  Do not append `@waiter.ucsd.edu`.
4. Enter your password.