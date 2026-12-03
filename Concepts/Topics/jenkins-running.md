## **. DevOps interview scenario**

**Interviewer:** Jenkins is running on a Linux server, but you cannot access it through port 8080. How would you troubleshoot?

**Your answer:**

First, I would check whether Jenkins is listening on port 8080.

```
sudo ss -tulnp | grep ':8080'
```

If the output shows LISTEN, I would verify the process name and PID.

Then I would check:

1\. Jenkins service status:

```
sudo systemctl status jenkins
```

2\. Jenkins application logs:

```
sudo journalctl -u jenkins -f
```

3\. Test locally:

```
curl -I http://localhost:8080
```

4. Check firewall rules and cloud security groups.
5. Verify whether Jenkins is bound to the correct network interface.

**My suggestion:** In your DevOps practice, use `ss -tulnp` as your primary command. It gives you both listening-port information and process details, which are very useful during production troubleshooting.
