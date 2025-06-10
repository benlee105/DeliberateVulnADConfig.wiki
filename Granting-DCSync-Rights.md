<details><summary>Overview of DCSync rights</summary>
  
1. Articles online will state to look for "DS-Replication-Get-Changes" and "DS-Replication-Get-Changes-All" in BloodHound
  
2. These correlate to "Replicating Directory Changes" and "Replicating Directory Changes All" permissions in AD.  

3. These permissions are used for DCSync! (https://www.alteredsecurity.com/post/a-primer-on-dcsync-attack-and-detection)

</details>

<details><summary>Granting DCSync rights</summary>
   
1. In AD Server, launch Active Directory Users and Computers > right click your domain > Properties    
  
2. Click Security > Click Add    
  
3. Add the user you want to give DCSync rights to, then tick "Replicating Directory Changes" and "Replicating Directory Changes All"    

</details>