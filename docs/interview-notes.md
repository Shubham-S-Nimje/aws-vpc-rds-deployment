# Interview Notes - Q&A Based on This Project

Questions I could realistically be asked about this project in an interview, with the answers I'd give.

---

**Q1. Why can't a NAT Gateway be placed in a private subnet?**
A NAT Gateway needs to reach the Internet Gateway itself to forward traffic outward. That's only possible if it sits in a subnet whose route table has a `0.0.0.0/0 → IGW` route - which is the definition of a public subnet. If placed in a private subnet, the NAT Gateway has no path to the internet either, so nothing behind it would get outbound access.

**Q2. Difference between a Security Group and a NACL?**
Security Groups are **stateful** (return traffic is automatically allowed) and operate at the **instance** level. NACLs are **stateless** (you must explicitly allow both inbound and outbound) and operate at the **subnet** level. In this project, Security Groups control which tier can talk to which (app → DB only), while NACLs act as an extra subnet-wide layer.

**Q3. Why is VPC Peering not transitive?**
If VPC A is peered with B, and B is peered with C, A still cannot reach C through B. Each peering connection is a direct, point-to-point relationship - AWS does not route through a peered VPC on your behalf. For connecting many VPCs together, AWS Transit Gateway is the standard alternative.

**Q4. What happens if the NAT Gateway is deleted? What if only the Elastic IP is released?**
Deleting the NAT Gateway removes outbound internet access for all private subnets routed through it - their `0.0.0.0/0` route becomes a black hole until it's updated or a new NAT Gateway is created. Releasing just the EIP while the NAT Gateway is running isn't possible without first deleting/disassociating the gateway - AWS keeps the EIP attached as long as the NAT Gateway exists.

**Q5. RDS Multi-AZ vs Read Replica - what's the difference?**
Multi-AZ keeps a synchronous standby copy in another AZ purely for failover - you don't query it directly, and it protects against AZ failure with automatic failover. A Read Replica is an asynchronous copy you _can_ query directly, mainly used to scale read traffic, and doesn't automatically fail over in the same way (though it can be promoted manually).

**Q6. Why does a DB Subnet Group need subnets in at least 2 AZs, even for a single-AZ RDS instance?**
AWS requires it so that if you later enable Multi-AZ or need to fail over, the infrastructure to place a standby in a different AZ already exists. It's a forward-compatibility requirement, not optional even for single-AZ deployments.

**Q7. If the app server has no public IP, how does `yum`/`apt` still work on it?**
Outbound traffic from the private subnet is routed through the NAT Gateway in the public subnet. The NAT Gateway has a public IP (via its Elastic IP) and performs the address translation, so the instance can still reach package repositories - it just can't be reached _from_ the internet.

**Q8. Difference between an Internet Gateway and an Egress-Only Internet Gateway?**
A standard IGW allows both inbound and outbound IPv4/IPv6 traffic for resources with public IPs. An Egress-Only Internet Gateway is IPv6-only and allows outbound traffic while blocking unsolicited inbound connections - it's the IPv6 equivalent of what a NAT Gateway does for IPv4.

**Q9. A teammate says "just make the RDS publicly accessible, it's faster to fix." What would you say?**
I'd push back - publicly accessible RDS exposes the database directly to the internet, relying only on the security group as a defense layer, which is a much bigger blast radius if that SG is ever misconfigured. The private-subnet + NAT approach keeps the database unreachable from the internet by network design, not just by a rule that could be changed later. The extra setup cost is one-time; the risk from skipping it isn't.

**Q10. How would you extend this design for multi-region disaster recovery?**
I'd replicate the VPC design in a second region, use RDS cross-region read replicas (or Multi-AZ + automated snapshots copied cross-region) for the database, and use Route 53 with health checks for failover/DNS routing between regions. Application deployment would need to be duplicated via infrastructure-as-code (e.g., Terraform) so both regions stay in sync.

---

## Quick-Recall Cheat Sheet

| Concept                  | One-line answer                                                  |
| ------------------------ | ---------------------------------------------------------------- |
| NAT Gateway location     | Public subnet always                                             |
| SG vs NACL               | SG = stateful/instance, NACL = stateless/subnet                  |
| Peering transitivity     | Not transitive - use Transit Gateway for many VPCs               |
| RDS public access        | Should be `No` for private-tier databases                        |
| DB subnet group          | Needs 2+ AZs even for single-AZ RDS                              |
| Multi-AZ vs Read Replica | Multi-AZ = failover (sync), Read Replica = scaling reads (async) |
