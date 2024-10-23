1) Get login and logoff records from Windows Events

![del 1](https://github.com/user-attachments/assets/740f5c45-b7db-4acd-a71c-6d5ceb0dc373)

2) We will create an empty array. Loop over each log returned by Get-Eventlog and process the records one by one to form a new custom return object.

A) New object will have 4 properties for display:

1. Time: TimeGenerated obtained originally from event logs
2. Id: InstanceId obtained originally from event logs
3. Event: Depending on the the value of InstanceID it will be Logon or Logoff
4. User: It will be obtained from the ReplacementStrings (an array) obtained originally from event logs.

B) Event logs will be obtained for the last 14 days

![del 2](https://github.com/user-attachments/assets/b50852e6-4bc7-4408-bce9-1e8a19e8a428)

3) (Research how to do this) Use System Security Principle SecurityIdentifier to translate the user id to username. Do this on the user property. The result should look like this:

![del 3](https://github.com/user-attachments/assets/74be4c57-f3d5-4cf4-8cc7-2ac0d8949a00)

4) Turn your script into a function such that:

A) it will take 1 input variable and return the table of results.
B) The input is the number of days for which you will obtain the logs.
C) Call your function with the parameter and print the results on the screen


5) Create another function to obtain computer start and shut-down times. The returned object will have the same properties as your first function. Time, Id, Event, User

Note: The EventId you can use for shut-downs is 6006. Find the EventId for start yourself. 
1. Time: TimeGenerated obtained originally from event logs
2. Id: EventId (Not InstanceId) obtained originally from event logs
3. Event: Assign a custom string value based on EventId
4. User: You can use the constant value: "System" 


6) Create another script file and use dot notation to call functions from your first script file. 
P.S. In the example below, two different functions were used to obtain shut-downs and starts. You can use a single function or two functions based on your choice.

![{AF878672-6FC2-4647-9833-D63926199044}](https://github.com/user-attachments/assets/65f531e2-9cae-4113-b7cf-576b81b69455)








