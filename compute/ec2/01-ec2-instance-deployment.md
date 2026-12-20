AWS EC2 Instance Deployment and Administration

1. Objective

Deploy an Amazon EC2 Linux virtual machine and understand the fundamental components involved in AWS compute infrastructure.

This lab focuses on instance provisioning, networking, access control, connectivity testing and basic server administration.

2. AWS Services Used

- Amazon EC2
- Amazon VPC
- Subnets
- Internet Gateway
- Route Tables
- Security Groups
- Amazon EBS

3. Architecture

A Linux EC2 instance deployed inside an AWS VPC subnet, with network access controlled through Security Groups.

Architecture diagram: To be added after implementation.

4. Implementation Plan

Step 1: Instance Configuration

- Select an appropriate Linux AMI.
- Select an eligible instance type.
- Configure the VPC and subnet.
- Configure storage.
- Configure instance access.

Step 2: Network Security

- Review inbound and outbound Security Group rules.
- Allow SSH access only from an authorized source IP.
- Avoid exposing unnecessary ports.

Step 3: Server Connectivity

- Connect to the Linux instance using SSH.
- Verify operating system information.
- Check hostname and system uptime.

Step 4: Server Health Checks

- Check CPU utilization.
- Check memory usage.
- Check disk utilization.
- Review running processes.
- Verify network connectivity.

5. Validation

The following evidence will be documented after implementation:

- EC2 instance status.
- Instance configuration.
- Successful SSH connectivity.
- Linux system information.
- CPU, memory and disk checks.
- CloudWatch monitoring evidence.

6. Troubleshooting Scenarios

- SSH connection timeout.
- Incorrect Security Group configuration.
- Instance status check failure.
- Insufficient disk space.
- High CPU utilization.

7. Security Considerations

- Restrict SSH access to trusted IP addresses.
- Never expose private keys or AWS credentials.
- Follow least-privilege access principles.
- Avoid unnecessary open inbound ports.

8. Resource Cleanup

Stop or terminate the EC2 instance after completing the lab, as appropriate. Review associated EBS volumes and other billable resources to avoid unexpected charges.

9. Results

Pending hands-on implementation and validation.

10. Key Learnings

To be updated after completing the lab.

---

Project status: Documentation prepared; hands-on implementation pending.

Author: Sidaray Khilare
