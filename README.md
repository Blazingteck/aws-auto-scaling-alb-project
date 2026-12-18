# AWS Auto Scaling & Load Balancer Deployment (Multi-AZ)

Highly available, self-scaling web infrastructure on AWS, built and load-tested across multiple Availability Zones.

**Skills demonstrated:** Amazon VPC · EC2 · Application Load Balancer · Auto Scaling Groups · Launch Templates · CloudWatch metrics · Security Groups · Linux (Apache)

## Architecture

```
User → Application Load Balancer → Auto Scaling Group → EC2 instances (Multi-AZ) → Custom VPC
```

## What I built

- Custom VPC (`10.0.0.0/16`) with public subnets across multiple Availability Zones
- Internet Gateway and route tables for public access
- Application Load Balancer across multiple AZs with a target group using HTTP health checks
- Launch Template with user-data bootstrap (Apache + instance ID display, so traffic distribution is visible)
- Auto Scaling Group with CPU target-tracking policy (50%)
- Security-group segmentation so EC2 instances only accept traffic from the load balancer

## Validation

- Simulated CPU load with `stress-ng` and verified automatic scale-out above 50% CPU
- Confirmed automatic scale-in when load reduced
- Observed traffic distributed only across healthy instances

## Troubleshooting highlights

- **Instances failing health checks** — traced to target-group port and security-group rules; corrected both.
- **Auto Scaling not triggering** — adjusted the CPU threshold and verified the CloudWatch metrics driving the policy.
- **Load balancer not routing** — fixed the listener configuration and target-group attachment.

## Outcome

A resilient, elastic AWS architecture that scales with real load and recovers from unhealthy instances — the core pattern behind production web tiers on AWS.

---

*Built by [Michael Onyekachukwu](https://github.com/Blazingteck) — Cloud Engineer (AWS) & Technical Support Specialist.*
