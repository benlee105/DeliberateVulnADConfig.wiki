<details><summary>Overview of DCSync rights</summary>
  
1. Articles online will state to look for "DS-Replication-Get-Changes" and "DS-Replication-Get-Changes-All" in BloodHound
  
2. These correlate to "Replicating Directory Changes" and "Replicating Directory Changes All" permissions in AD.  
  
![image](https://github.com/user-attachments/assets/ba0c54df-83ca-4962-bc78-b91c717ae013)

3. These permissions are used for DCSync! (https://www.alteredsecurity.com/post/a-primer-on-dcsync-attack-and-detection)

</details>

<details><summary>Granting DCSync rights</summary>
    
1. In AD Server, launch Active Directory Users and Computers > right click your domain > Properties    
  
![image](https://github.com/user-attachments/assets/51edcd79-dfe6-4f68-9c57-1fc21088f930)

2. Click Security > Click Add    
  
![image](https://github.com/user-attachments/assets/d844c50f-2930-463d-bd1d-7775c78a6f4b)

3. Add the user you want to give DCSync rights to, then tick "Replicating Directory Changes" and "Replicating Directory Changes All"    

![image](https://github.com/user-attachments/assets/08a2dbab-50f2-42a7-a7fe-eab73a0f8124)



</details>