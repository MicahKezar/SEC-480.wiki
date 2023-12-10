* Determine the tcp port that Bert is listening on
* Fuzz the Bert Service
* Develop a Bert Remote Buffer Overflow Exploit

# Step 1: Determining the Listening Port
Once you run Bert.exe inside of Immunity Debugger, we can now find the TCP port. To do this, find the PID of bert.exe. Go to Task Manager, Details, and go to bert.exe.

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/f910b227-21f6-449b-8ad9-d28da85fc7d4)

In my case, the PID is 6100. Now we can find the matching PID in the Active Connections tab of netstat.

run `netstat -aon` in powershell.

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/edaee92d-2877-42a9-81b3-0272558da927)

As we can see, PID 6100 is running on 0.0.0.0:8777. This is the port we will be targetting on Kali.

## Check connectivity from Kali -> Bert

We can run a simple test and do `nc -nv x.x.x.x 8777`. This verifies we can connect to Bert.

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/e5b188a1-4aed-4385-bbca-d725c448f43c)

After this, we can start Fuzzing.

# Step 2: Fuzzing
