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
## First Fuzzing Script
We can now change around our first fuzzing script from the previous lab to target Bert.

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/70857339-a7b9-4121-b654-484c0a7b3256)

Now we can try running our Fuzzer:

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/7ac3acb8-4139-46f9-9c80-41ff137950d9)

And as we can see, there are a bunch of A's showing up in the Immunity Debugger.
![image](https://github.com/MicahKezar/SEC-480/assets/71364527/502e5df0-1dd0-4ec0-b765-300b03398448)

Now we can try our second fuzzing script. 

## Second Fuzzing Script
First things first, let's generate a pattern with msf. `msf-pattern_create -l 5900`. This generates a pattern like this:

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/dc6abf46-77db-41f4-86c3-b92607de1854)

Now we can throw this into our second fuzzing script.

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/f7c8f43b-321c-4a0a-9277-0c0792da90c9)

Lastly, let's run our Fuzzer and see the results in the Debugger.

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/54d14223-d51a-4e79-82ea-08361516fb24)

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/283cd247-9d99-450f-9c56-91ffb74587cb)

Now we can see our EIP of 67433167. Make note of this. We can now create a pattern offset with msf using this command: `msf-pattern_offset -l 5900 -q 67433167'.

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/bc57e1a8-0f7a-4856-8f57-addb12323315)

## BadChars Fuzzing Script
Now we can plug this offset and our EIP into the badchars fuzzer we have. 

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/1df905e2-440b-4cd5-b01a-c54adf716966)

Now we run it:

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/f147ead9-3b0b-4efb-8959-82026c435fd9)

Now we can see the changes made in Immunity Debugger.

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/3c7211b2-d675-401c-aa72-83dda9d41ec5)

## Metasploit Fuzzer
Now we can do our msfvenom shell_reverse_tcp command to get our shellcode to put in our fuzzer6.

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/30eb2024-e195-431c-849e-3fa9e12e231b)

Now our Fuzzer should look something like this:

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/7bd1b7a9-69c0-4254-bf73-7ec8f83e1396)

When we run our new fuzzer and have a listener on our new port (7777), we should have a reverse shell connection.

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/ed23a822-33c1-4a06-a935-ad648d6c4eb1)

Voila!
