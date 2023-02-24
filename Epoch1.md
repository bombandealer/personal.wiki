Write up for THM room Epoch
https://tryhackme.com/room/epoch

Opening up the page we see simple input box and Convert button. I used epoch converter from https://www.epochconverter.com/ to get some sample epoch date, 167721998.

Now to input this into the box and see what convert does:

Input: 167721998 Output: Sat Apr 26 05:26:38 UTC 1975

As suspected, we get a date. Let's see if we can inject a command, so I'm simply adding a semicolon and ls command after the epoch date and found out that yes, we can insert commands.

Input: 167721998;ls Output: Sat Apr 26 05:26:38 UTC 1975 go.mod go.sum main main.go views

This means we can run Linux commands on the system. The hint of the question says: “The developer likes to store data in environment variables, can you find anything of interest there?” So environment variables are the key here. We can get those with the env command:

Input: 167721998;env Output: Sat Apr 26 05:26:38 UTC 1975 HOSTNAME=e7c1352e71ec PWD=/home/challenge HOME=/home/challenge GOLANG_VERSION=1.15.7 FLAG=flag{this_is_not_the_actual_flag} SHLVL=1 PATH=/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin _=/usr/bin/env

In the output we find a variable called FLAG with a value that is the answer for the room's only question. The actual flag is not revealed in this write up, but with these steps you can find out the flag for yourselves.