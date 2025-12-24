# Log Hunt

This is a very easy general skills challenge that acts as a nice introduction into the CTF.
It can be solved easily with some basic bash scripting.

### The challenge

We are given the following prompt:

> Our server seems to be leaking pieces of a secret flag in its logs. The parts are scattered and sometimes repeated. Can you reconstruct the original flag? Download the logs and figure out the full flag from the fragments.

We are given one file `server.log` which contains assorted log outputs from 1990,

let's read the top of the file with head. `$ cat server.log | head -n 10`

```log
[1990-08-09 10:00:10] INFO FLAGPART: picoCTF{us3_
[1990-08-09 10:00:16] WARN Disk space low
[1990-08-09 10:00:19] DEBUG Cache cleared
[1990-08-09 10:00:23] WARN Disk space low
[1990-08-09 10:00:25] INFO Service restarted
[1990-08-09 10:00:33] WARN Disk space low
[1990-08-09 10:00:38] ERROR Connection lost
[1990-08-09 10:00:46] ERROR Failed login attempt
[1990-08-09 10:00:48] INFO User logged in
[1990-08-09 10:00:50] INFO User logged in
```

The first log provides us the first chunk of the flag, with the log detail containing the string `FLAGPART`.

We can look for all the logs with the FLAGPART label using `grep`. `$ cat server.log | grep FLAGPART | head -n 10`

```log
[1990-08-09 10:00:10] INFO FLAGPART: picoCTF{us3_
[1990-08-09 10:02:55] INFO FLAGPART: y0urlinux_
[1990-08-09 10:05:54] INFO FLAGPART: sk1lls_
[1990-08-09 10:05:55] INFO FLAGPART: sk1lls_
[1990-08-09 10:10:54] INFO FLAGPART: cedfa5fb}
[1990-08-09 10:10:58] INFO FLAGPART: cedfa5fb}
[1990-08-09 10:11:06] INFO FLAGPART: cedfa5fb}
[1990-08-09 11:04:27] INFO FLAGPART: picoCTF{us3_
[1990-08-09 11:04:29] INFO FLAGPART: picoCTF{us3_
[1990-08-09 11:04:37] INFO FLAGPART: picoCTF{us3_
```

The flag can be trivially assembled by hand from here, but why not do it in bash for fun :)

We use `cut` to extract the flag fragments, `uniq` to remove duplicate lines, `head` to extract only one set of fragments, and `tr` to join the parts into one line.

```bash
cat server.log | grep FLAGPART | cut -d' '  -f5-6 | uniq | head -n 4 | tr -d "\n"
```

This gives us the final flag: `picoCTF{us3_y0urlinux_sk1lls_cedfa5fb}`
