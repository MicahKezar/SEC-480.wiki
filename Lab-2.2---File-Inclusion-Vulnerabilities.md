# File Inclusion Vulnerabilities

For this assignment, we had to practice our directory traversal skills. The first deliverable was rather simple, and we abused the ../../ trick within a URL to change the directory we were in. We could eventually reach the /etc/passwd, or anything we wanted.

### Deliverable 1
![image](https://github.com/MicahKezar/SEC-480/assets/71364527/48e6aba6-da6b-49c6-a9d9-ab62aa6dc515)


## RFI
For RFI, I created an rfi.html file, copied php.ini to my file-inclusion directory, made sure allow_url_include was on, and then restarted my PHP server. Everything worked perfectly. 

### Deliverable 2
![image](https://github.com/MicahKezar/SEC-480/assets/71364527/b194852b-48c9-4264-a7b1-73cab2988982)

To include the rfi.html in the page, all you have to do is add the other URL to the 8000 server in the SAME URL as the 9000. The picture below will explain it better.

### Deliverable 3
![image](https://github.com/MicahKezar/SEC-480/assets/71364527/6df74847-bf63-4867-9311-eec8b8255f63)


For Deliverable 4, in order for me to execute a single command, I made my rfi.php and then wrote this super simple PHP code:

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/10b5c5d0-df35-41ce-9349-54500c14ff6d)

The PHP exec command will simply run a command. This is a very good PHP command, but a very dangerous one to be kept alive on PHP servers. Here, I'm only having it run "ip addr".

The output when going to the website works perfectly.

![image](https://github.com/MicahKezar/SEC-480/assets/71364527/de3891cd-c24d-4940-b2b4-97ed3265ff89)


