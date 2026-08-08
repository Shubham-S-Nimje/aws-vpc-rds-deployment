# Troubleshooting Log

Real issues hit while building this project, and how each was diagnosed and fixed. Documented in the format used for incident tickets.

---

### Issue 1 - Private subnet instances had no internet access

**Symptom**

```
[ec2-user@app-server ~]$ ping google.com
PING google.com (142.250.143.101) 56(84) bytes of data.
(no reply  -  request timed out)
```

**Investigation**

- Checked the NAT Gateway's subnet → it was created inside the **private** subnet instead of the public subnet.
- A NAT Gateway needs a route to the Internet Gateway to function. Since it was sitting in a subnet whose route table had no IGW route, the NAT Gateway itself could not reach the internet.

**Fix**

1. Deleted the misconfigured NAT Gateway.
2. Re-created it inside the **public subnet**, attached to an Elastic IP.
3. Updated the private route table's `0.0.0.0/0` route to point to the new NAT Gateway ID.
4. Re-tested `ping`/`curl` from the app server - worked.

**Takeaway:** NAT Gateway must live in a public subnet even though it serves private subnets.

---

### Issue 2 - RDS connection timing out from the app server

**Symptom:** `mysql -h <rds-endpoint> -u admin -p` hangs and eventually times out.

**Checklist used**

- [ ] Is the DB Subnet Group using the correct private subnets?
- [ ] Does `db-sg` allow inbound 3306 from `app-sg`?
- [ ] Are NACLs on the DB subnet blocking the port (inbound AND outbound ephemeral range)?
- [ ] Is RDS still in "creating" or "modifying" state?

**Fix:** In this case the security group only allowed a specific IP instead of referencing `app-sg` as the source. Changed the inbound rule to reference the security group instead of an IP, which is the correct pattern for EC2-to-RDS access.

---

### Issue 3 - `catalina.sh start` → Permission denied

**Symptom**

```
[root@sarab bin]# ./catalina.sh start
-bash: ./catalina.sh: Permission denied
```

**Cause:** The `.sh` scripts lost their execute bit during extraction from the tar.gz.

**Fix**

```bash
chmod +x *.sh
./catalina.sh start
```

---

### Issue 4 - VPC Peering connection "Active" but instances still can't reach each other

**Checklist used**

- [ ] Route tables updated on **both** VPC sides (peering alone does nothing without routes)
- [ ] Security group allows the peer VPC's CIDR or SG
- [ ] Testing with private IP, not public IP
- [ ] CIDR ranges on both VPCs don't overlap

**Fix:** Missed adding the return route on the second VPC's route table - peering showed Active but only one direction had a route. Added the missing route and connectivity worked both ways.

---

## General Debugging Approach Used

1. Reproduce the failure with a simple command (`ping`, `curl`, `mysql client`) before touching any config.
2. Work from the network layer outward: subnet → route table → gateway (IGW/NAT) → security group → NACL.
3. Change one thing at a time and re-test - never fix multiple layers at once, or you won't know which fix actually worked.
