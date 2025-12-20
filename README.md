1. Confirm No Internet Connectivity
   
    On VM Honeypot, run:
   
        ping 8.8.8.8
   
    Expected result:

        Network unreachable
 

3. Honeypot Execution
   
    On VM Honeypot:
   
        python3 honeypot.py
   Console output:

         Listening on 0.0.0.0:2222
 

5. Verify Internal IP Addresses
On both VMs:
 

       VM Honeypot-192.168.134.3

       VM Attack Client-192.168.134.5




6. Controlled Attack Simulation Using Netcat
   
    On VM Attack Client ran:
 
         nc 192.168.134.3 2222

 
     Expected:

            Banner displayed (SSH-2.0-OpenSSH_7.4). Honeypot verifying connection from Attack Client

 
5. Send Simulated “Attack” Input:

        test

        admin

        password

        no mas


After each line, the honeypot will respond with:

        Permission denied
 



After closing the Attack Client VM, I go back to honeypot, open another terminal to access logs:

 


