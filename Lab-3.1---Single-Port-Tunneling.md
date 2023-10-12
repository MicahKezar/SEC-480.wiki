## Scenario 1
Our first scenario involves a target based web server listening only to localhost.  We do have SSH access as a limited user to that host but cannot browse directly to the vulnerable web service.

We have to create a Forward Tunnel to get around firewalld. To do this, we need to SSH into Rocky, have a secondary SSH session invoked that allows us to curl the newly bound local address. 

### Deliverable 1
![image](https://github.com/MicahKezar/SEC-480/assets/71364527/4f4f6918-cc0a-498a-897f-a9aecd6ec5e2)


## Scenario 2
Let's say you don't have direct ssh access to the target but rather you have an interactive console like a reverse shell that you acquired during the process of landing a foothold on the target.  Maybe the target doesn't have ssh services running at all.  We can still use the ssh client on the target to create a tunneling condition with the target.  In this case Kali would be the ssh server.  Great care needs to be taken so that your target doesn't actually reach over and exploit you.

For this scenario, we need to do a little bit more than we did for scenario 1. We need to create a netcat listener on kali, invoke a bash shell on rocky, and catch the shell on Kali. 

### Deliverable 2
![image](https://github.com/MicahKezar/SEC-480/assets/71364527/88bfc9d4-2c1f-42a7-b1fd-89199f639520)

Lastly, we need to create a passwordless user on kali. This can be done with `useradd -m -s /usr/bin/bash trashacc`.

Note: If you're still prompted with a password, `passwd -d USER` is a very helpful command. 

Now that we have a new user, ssh back into Rocky and create an ssh keypair with `ssh-keygen`. 

Transfer that public key to the throwaway account's authorized_keys file. Once that's done, `chmod 700` the .ssh file, and `chmod 600` the authorized_keys file. 

Once this is all done, restart sshd and pray that it works.

Another Note: If it doesn't work, you might have to edit the sshd_conf and uncomment `#PubkeyAuthentication yes`

### Deliverable 3
![image](https://github.com/MicahKezar/SEC-480/assets/71364527/afc92f1b-e0e6-4060-b098-d120d762138c)
