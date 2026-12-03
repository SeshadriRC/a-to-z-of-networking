Your command is used to identify **which TCP/UDP ports are currently listening on your Linux machine and which processes are using them.**

Let's break down your output.

## **1. Understand the command**

```
netstat -tulnp | grep LISTEN
```

| Option        | Meaning                                           |
| ------------- | ------------------------------------------------- |
| `-t`          | Display TCP connections                           |
| `-u`          | Display UDP connections                           |
| `-l`          | Display listening ports                           |
| `-n`          | Display IP addresses and port numbers numerically |
| `-p`          | Display PID and process name                      |
| `grep LISTEN` | Filter entries containing LISTEN                  |

**Why did you get a warning?**

```
(No info could be read for "-p": geteuid()=1000 but you should be root.)
```

Your current Linux user is not root.

The `-p` option requires root privileges to display process information for all processes.

Try:

```
sudo netstat -tulnp | grep LISTEN
```

## **2. Understand your output**

You received three entries:

**Entry 1:**

```
tcp  0  0  127.0.0.53:53  0.0.0.0:*  LISTEN  -
```

**Entry 2:**

```
tcp  0  0  10.255.255.254:53  0.0.0.0:*  LISTEN  -
```

**Entry 3:**

```
tcp  0  0  127.0.0.54:53  0.0.0.0:*  LISTEN  -
```

Let's understand the columns.

| Column          | Meaning                              |
| --------------- | ------------------------------------ |
| `tcp`           | Protocol                             |
| `0`             | Receive queue                        |
| `0`             | Send queue                           |
| `127.0.0.53:53` | Local IP and listening port          |
| `0.0.0.0:*`     | Remote address wildcard              |
| `LISTEN`        | Waiting for incoming TCP connections |
| `-`             | Process information unavailable      |

## **3. What is port 53?**

Port **53 is the standard DNS port**.

DNS stands for Domain Name System.

For example, when you execute:

```
ping google.com
```

Your system needs to resolve `google.com` into an IP address.

A DNS resolver handles this name resolution.

Your output shows DNS-related listening addresses:

- `127.0.0.53:53` – Local DNS stub resolver.
- `127.0.0.54:53` – Another local DNS stub listener provided by systemd-resolved.
- `10.255.255.254:53` – An additional DNS listening address, commonly associated with the WSL networking environment in your setup.

The first two addresses are loopback addresses, meaning they are intended for local communication.

## **4. Why are there three DNS entries?**

Your terminal shows:

```
sesha@Sesha-PC:~$
```

This suggests you are working in your Ubuntu environment under WSL.

Ubuntu commonly uses `systemd-resolved` for DNS resolution.

You can verify the DNS service using:

```
systemctl status systemd-resolved
```

Check DNS configuration:

```
cat /etc/resolv.conf
```

Check listening ports:

```
sudo ss -tulnp
```

`ss` is the modern replacement for `netstat` on most Linux distributions.

## **5. Important interview questions**

**Q1. What is the difference between LISTEN and ESTABLISHED?**

- LISTEN: Application is waiting for incoming connections.
- ESTABLISHED: A TCP connection has been successfully established.

**Q2. How do you check which process is using port 8080?**

```
sudo ss -tulnp | grep ':8080'
```

**Q3. How do you check whether port 8080 is listening?**

```
sudo netstat -tuln | grep ':8080'
```

**Q4. How do you identify which process is using port 8080?**

```
sudo lsof -i :8080
```

**Q5. What is the difference between 127.0.0.1 and 0.0.0.0?**

- `127.0.0.1`: Loopback address; accessible only from the same machine.
- `0.0.0.0`: When used as a listening address, it means the service accepts connections on all available IPv4 interfaces.

## **6. Try this hands-on exercise**

Run these commands in your Ubuntu terminal:

```
# 1. Display all listening TCP and UDP ports
sudo ss -tulnp

# 2. Check DNS port 53
sudo ss -tulnp | grep ':53'

# 3. Check SSH port 22
sudo ss -tulnp | grep ':22'

# 4. Check port 8080
sudo ss -tulnp | grep ':8080'

# 5. Display all running listening TCP connections
sudo ss -tnlp
```

**DevOps interview tip:** When an application is not accessible, one of the first troubleshooting steps is to check whether the application is actually listening on the expected port.

For example, if Jenkins is not accessible on port 8080, check whether the Jenkins process is listening, whether it is bound to the correct interface, and whether firewall or network rules are blocking access.
