Both commands are used to check whether **port 8080 is listening on your Linux machine**, but they differ in the utility and the information displayed.

## **1. Command comparison**

**Command 1: Using&#x20;**`ss`

```
sudo ss -tulnp | grep ':8080'
```

**Command 2: Using&#x20;**`netstat`

```
sudo netstat -tuln | grep ':8080'
```

| Option | `ss`                 | `netstat`         |
| ------ | -------------------- | ----------------- |
| `-t`   | TCP                  | TCP               |
| `-u`   | UDP                  | UDP               |
| `-l`   | Listening ports      | Listening ports   |
| `-n`   | Numeric addresses    | Numeric addresses |
| `-p`   | Process name and PID | Not included      |

The important difference is that your first command contains `-p`, whereas the second doesn't.

## **2. Example output**

Suppose Jenkins is running on port 8080.

**Using ss:**

```
Netid  State  Local Address:Port  Peer Address:Port  Process
tcp    LISTEN 0.0.0.0:8080         0.0.0.0:*          users:(("java",pid=1234,fd=45))
```

You can identify:

- Protocol: TCP
- State: LISTEN
- Port: 8080
- Process: java
- PID: 1234

**Using netstat:**

```
Proto  Recv-Q  Send-Q  Local Address  Foreign Address  State
tcp    0       0       0.0.0.0:8080   0.0.0.0:*        LISTEN
```

You can identify:

- Protocol: TCP
- Port: 8080
- State: LISTEN

But you cannot see the process name or PID because you didn't specify `-p`.

To display that information:

```
sudo netstat -tulnp | grep ':8080'
```

## **3. What is the actual difference between ss and netstat?**

| Feature             | ss                | netstat            |
| ------------------- | ----------------- | ------------------ |
| Full name           | Socket Statistics | Network Statistics |
| Package             | iproute2          | net-tools          |
| Performance         | Generally faster  | Generally slower   |
| Status              | Modern utility    | Legacy utility     |
| Process information | Supported         | Supported          |
| Socket information  | More detailed     | Less detailed      |

`ss` is generally preferred on modern Linux systems. `netstat` is still useful when working with older environments.
