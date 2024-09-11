## Process Management - 1

# 1) Write a PowerShell script that lists every process for which ProcessName starts with 'C'.

![pat 1](https://github.com/user-attachments/assets/d77f69b8-46ff-4e01-9a98-c6b3e25bf5df)

Explanation: This command retrieves all processes and filters those whose ProcessName starts with 'C'.

# 2. List Every Process Where the Path Does Not Include "system32"

![pat2](https://github.com/user-attachments/assets/47b521ba-7af5-45a8-9a1e-2ad2819aee82)

Explanation: This command lists all processes where the path does not contain "system32". Note that the Path property might not be available for all processes, so this might only show processes with the Path property.

# 3. List Every Stopped Service, Order Alphabetically, and Save to CSV

![pat 3](https://github.com/user-attachments/assets/ee391da4-ee0f-4b51-9b2a-8cc005f4c42a)

Explanation: This command retrieves all stopped services, sorts them alphabetically by DisplayName, and saves the list to stopped_services.csv.

# 4) Write a PowerShell script that 
     a) If an instance of it is not running already, it starts Google Chrome web browser and directs it Champlain.edu
     b) If an instance is already running, stops it

Chrome Running 

![unnamed](https://github.com/user-attachments/assets/63831db2-4742-456b-9f2c-6b365f7df053)

After I Run The Script 

No Chrome Running

![pattyy](https://github.com/user-attachments/assets/d7c110dc-6125-4287-96ed-28bc3371ae26)







