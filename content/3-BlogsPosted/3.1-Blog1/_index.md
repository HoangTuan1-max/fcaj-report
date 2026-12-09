---
title: "Blog 1"
date: 2026-12-06
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# You opened the port but still cannot reach your EC2 instance? How Security Groups and Network ACLs differ, and how to find the layer that blocks you

*Posted in the AWS Study Group VN community:* https://www.facebook.com/groups/awsstudygroupfcj/posts/2365008700930755/

You open port 80 in the Security Group but the request still times out. Or you open the inbound direction and the response never comes back. Often the culprit is not the Security Group but another layer right next to it: the Network ACL. In this post I put together, from the AWS VPC documentation, how the two layers differ, three common traps, and how to find which layer is blocking.

I rely on the documentation and have not tried every case myself, so the checking steps below are suggestions for you to try.

![Security Group and Network ACL on the path of traffic to an instance, three common traps and how to find the blocking layer](/images/3-BlogsPosted/blog1-network.png)

**Two layers that filter traffic**

A Security Group (SG) is attached to each instance, while a Network ACL (NACL) is attached to the whole subnet. Traffic from the internet to an instance must be allowed by both layers.

- A Security Group is stateful: the response to allowed traffic goes through without a rule for the opposite direction. An SG has only allow rules, no deny rules. A new SG allows no inbound traffic yet, and allows all outbound traffic.
- A Network ACL is stateless: the response needs its own rule. A NACL has both allow and deny rules, numbered 1 to 32766, evaluated from the lowest number and stopping at the first match. The list always ends with a * rule that denies everything not matched. The default NACL of a VPC allows everything.

**Trap 1: forgetting ephemeral ports on the return path**

Because a NACL is stateless, opening port 443 inbound is not enough. The client picks an ephemeral port to send the request, and the response comes back to exactly that port. The range depends on the client's operating system: many Linux kernels (including Amazon Linux) use 32768 to 61000, Windows Server 2008 and later use 49152 to 65535, and requests from Elastic Load Balancing use 1024 to 65535. The outbound rule of the NACL must allow that range. To cover every kind of client, the documentation suggests opening 1024 to 65535, then adding deny rules for the ports in that range you do not want.

**Trap 2: the rule numbers of a NACL**

A NACL stops at the first matching rule. If you have a deny rule numbered 90 and an allow rule numbered 100 for the same source, the traffic is still blocked even though the allow rule comes right after. The documentation recommends numbering in steps of 10 or 100 so you can insert rules later.

**Trap 3: it is not always the rules**

Before editing rules, check the path: does the subnet have a route to an internet gateway, and does the instance have a public IPv4 address or an Elastic IP? If either is missing, you still cannot reach it from the internet even with the SG and NACL fully open.

**Finding which layer is blocking**

VPC Reachability Analyzer is a configuration analysis tool: you pick a source and a destination, and if the destination is not reachable it identifies the blocking component, for example a security group, network ACL, route table or load balancer.

VPC Flow Logs record each flow as ACCEPT or REJECT. Since an SG is stateful and a NACL is stateless, if you see ACCEPT for the inbound direction but REJECT for the response going out, suspect the NACL. The documentation has a ping example: the NACL allows inbound ICMP but not outbound, and the flow log shows one ACCEPT record for the incoming ping and one REJECT record for the response.

A small note: when you open port 22 (SSH) or 3389 (RDP), the documentation recommends allowing only specific IP address ranges. Using 0.0.0.0/0 means anyone can reach the instance on that port.

**The order I suggest for checking**

1. Is the application running and listening on the right port?
2. The route to the internet gateway and the public IP.
3. Security Group: is there an inbound rule for the right port and source?
4. Network ACL: inbound rules, outbound rules (ephemeral ports) and rule numbers.
5. Still unclear? Run Reachability Analyzer or look at Flow Logs.

Which one do you run into most: forgetting ephemeral ports in the NACL, a missing route, or a low-numbered deny blocking by mistake? Let me know.

**References:**

- Control traffic to your AWS resources using security groups: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html
- Security group rules: https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html
- Control subnet traffic with network access control lists: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html
- Custom network ACLs (ephemeral ports): https://docs.aws.amazon.com/vpc/latest/userguide/custom-network-acl.html
- Default network ACL: https://docs.aws.amazon.com/vpc/latest/userguide/default-network-acl.html
- Enable internet access using an internet gateway: https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html
- Flow log record examples (security group and network ACL rules): https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-records-examples.html
- What is Reachability Analyzer?: https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html

#AWS #AWSStudyGroup #FCAJ #AmazonVPC #SecurityGroup #NetworkACL